Before we can send message to device from a service we need to know if the device is awake and if not then wake it up. This is where Aeris AerPort comes into picture.

## Find out if my device is in data session

Use AerPort AerAdmin API to get the device network details. This provides following details for the device:

    {
      transactionID: "be0c7170-0911-11e7-811b-06a3b9584577",
      resultCode: 0,
      resultMessage: "OK",
      opCompletionTimestamp: "2017-03-14T23:55:46.000Z",
      networkResponse: [{
        ICCID: "89185000161110126516",
        IMSI: "204043397043272",
        MDN: "11835778072",
        MSISDN: "11835778072",
        dataSession: {
          ipAddress: "10.133.150.203",
          serviceType: "3G",
          apn: "aer.aerisapn.net,iot.aer.net",
          lastStartTime: "2017-03-14T23:32:21.000Z",
          lastStopTime: "2017-03-14T23:39:22.000Z"
        },
        registration: {
          isRegistered: true,
          lastRegistrationTime: "2017-03-14T22:54:30.000Z",
          lastRegistrationLocation: "120631380740",
          lastSmsMTTime: "2017-03-14T23:55:16.000Z"
        }
      }]
    }

getNetworkStatus in aerCaaSClient.js shows how to obtain network status from AerAdmin. All you need is accountId, deviceProfileId and apiKey which you can easily get from neo portal. < API Key is not available on Neo Portal>. You can look at full documentation of AerAdmin API here http://neo.aeris.com/sim-management/apis/


## Send SMS message to device to wakeup device

Use AerPort AerFrame APIs to send SMS to device. All you need is IMSI of the device and apiKey. The IMSI can be obtained from network status response.

sendSms in aerCaaSClient.js shows how to send sms to device using AerFrame API. You can look at full documentation of AerFrame API here http://neo.aeris.com/support/apis/aerframe-2/

## Wakeup Device

Just sending SMS to device not going to do the magic to wakeup the device. We need to write code to receive the SMS on the device and do something meaningful with it. The code in smsListener.js and sms.js does exactly that. It uses a library called Gammu to read SMS from inbox on modem. Another alternative would be to interact directly with serial port of the modem and send AT commands. You can look at https://github.com/emilsedgh/modem for reference on how to interact with serial port. For me the AT command option didn't work consistently and I guess mostly it was because of device lock issue (device trying to connect to network and my app/gammu trying to read sms at the same time). I will spend more time on it and post updates later.

One of the benefits of Gammu is that it hides all the complexities of identifying device and figuring out which AT commands would work for specific modem. Without Gammu you will need to figure out the commands yourself from modem documentation. However, Gammu cli adds the overhead of starting the child process and initial setup everytime.

The code in smsListener.js brings up wwan0 interface when new SMS message with specific payload is received. The code keeps the wwan0 interface up for certain duration, which is specified in the SMS and after that it brings it down. The SMS format is shown just as an example and the code at present is not doing all the required validations.

As soon as the interface is up and data connection is established, the MQTT client in amp-device-sdk.js connects to IoT Hub. At this point device is connect to IoT Hub, listening for command from cloud and ready to send response/notification to cloud.

The code in amp-device-sdk.js publishes all available IP interfaces as soon as MQTT connection is established. So a quick test of this would be to check the IoT Hub UI for the message count.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IoTHubMessageOverview.png)

## Send/Receive message to/from device

Now we have control over the device i.e. we can bring it online at will. We are now ready to send command to device and receive messages from device. 

Sending and consuming messages on the service side via IoT Hub to device is more complicated that I initially anticipated. We need to use additional Azure services to get it working. 

## Azure Service Bus

This service provides queuing services. Azure allows routing messages from IoT Hub to queues which can then be consumed by queue consumers like the one we will write below. Following screenshot shows how to create Service Bus.

### Create Service Bus 

This sets up an instance of Service Bus service for you.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/CreateServiceBus.png)

### Create Service Bus Queue

This creates the queue to which the messages will be routed.

https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/CreateServiceBusQueue.png

### View Service Bus Queue

This is where we can view the statistics of queue and also obtain the connection string (Shared Access Policies) that will be used to connect to the service.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/ViewServiceBusQueue.png)

### Create IoT Hub Messaging Endpoint

This would point to the Service Bus Queue created in above step

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IoTHubMessagingEndpoint.png)

### Create IoT Hub Messaging Route

To route messages from IoT Hub to endpoint created in above step

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IoTHubMessagingEndpointRouting.png)

Now we have all the setup done and ready to resume coding.

To connect to Azure Service Bus we use SDK provided by Azure. There is lot of code in SDK to figure out what protocol is used to communicate with IoT Hub. The options are HTTP and AMQP. 

    var serviceClient = Client.fromConnectionString(connectionString);
    serviceClient.open(function(err) {
      if (err) {
        console.error('Could not connect: ' + err.message);
      } else {
        serviceClient.getFeedbackReceiver(receiveFeedback);
        var message = new Message(JSON.stringify(payload));
        message.ack = 'full';
        message.messageId = uuidV4();
        console.log('Sending message: ' + message.getData());
        serviceClient.send(targetDevice, message, printResultFor('send'));
        pendingFeedback[targetDevice] = Date.now();
        var timeout = setTimeout(sendShoulderTap, 10000, message, targetDevice, serviceClient);
      }
    });

Following snippet shows how to receive the messages from IoT Hub. However, the snippet gets you only one message at a time. You need to run the below code in loop to get messages. I couldn't figure out way to receive messages as a stream. I understand that it may be possible to route message automatically to other services in Azure but if I need to write my custom consumer, I have no option but to poll in a tight loop. The code in c2dPublisher.js polls every 5 second.

    var serviceBusService = azure.createServiceBusService(serviceConfig.serviceBusEndpoint);
    sbService.receiveQueueMessage(queueName, {
      isPeekLock: true
    }, function(err, lockedMessage) {
      if (err) {
        if (err == 'No messages to receive') {
          //console.log('No messages');
        } else {
          callback(err);
        }
      } else {
        callback(null, lockedMessage);
      }
    });

I will be honest that network status of a device from Aeris AerPort system may not be accurate in some edge cases when device disconnects abruptly. In such cases relying on AerPort status alone may lead to cases where the application may remain disconnected instead of shouldertapping the device. To overcome this we build some intelligence in the service. We use status from AerPort and also timely ack from device to findout if device is in session. If not, we use shouldertap to wakeup the device. Here is how it is being done in this project (refer c2dPublisher.js):

* **sendMessage**: Publish message on IoT Hub and also put an entry on cache with index as deviceId and current time. It also starts a 10 second timer and wait for ack from device.
* **processMessage**: Received message from ServiceBus. As soon as it receives the message it deletes the entry corresponding to device from cache.
* **sendShoulderTap**: This is invoked once the timer set in sendMessage expires. This method uses network status from AerPort and timely ack from device to determine if device is in data session and connected to IoT Hub.




***

[>>>Test E2E solution](https://github.com/aerisiot/azure-shouldertap-js/wiki/Test-E2E-solution)
