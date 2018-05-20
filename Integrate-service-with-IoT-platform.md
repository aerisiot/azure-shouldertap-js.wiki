Before we can send messages to the device from a service we need to know if the device is awake and if not then wake it up. This is where Aeris AerPort comes into the picture.

## Find out if my device is in a data session

Use the AerPort AerAdmin API to get the device network details. This provides the following details for the device:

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

getNetworkStatus in aerCaaSClient.js shows how to obtain the network status from AerAdmin. All you need is accountId, deviceProfileId, and apiKey which you can easily get from the neo portal. You can look at the full documentation of the AerAdmin API here http://neo.aeris.com/sim-management/apis/


## Send SMS message to device to wakeup device

Use the AerPort AerFrame APIs to send an SMS to the device. All you need is the IMSI of the device and your apiKey. The IMSI can be obtained from the network status response.

sendSms in aerCaaSClient.js shows how to send an sms to the device using the AerFrame API. You can look at the full documentation of the AerFrame API here http://neo.aeris.com/support/apis/aerframe-2/

## Wakeup Device

Just sending an SMS to the device is not going to do the magic to wake up the device. We need to write code to receive the SMS on the device and do something meaningful with it. The code in smsListener.js and sms.js does exactly that. It uses a library called Gammu to read SMS from the inbox on the modem. Another alternative would be to interact directly with the serial port of the modem and send AT commands. You can look at https://github.com/emilsedgh/modem for a reference on how to interact with the serial port. For me the AT command option didn't work consistently and I guess mostly it was because of device lock issue (device trying to connect to the network and my app/gammu trying to read sms at the same time). I will spend more time on it and post updates later.

One of the benefits of Gammu is that it hides all the complexities of identifying the device and figuring out which AT commands would work for a specific modem. Without Gammu you will need to figure out the commands yourself from the modem documentation. However, Gammu cli adds the overhead of starting the child process and initial setup every time.

The code in smsListener.js brings up wwan0 interface when a new SMS message with a specific payload is received. The code keeps the wwan0 interface up for a particular duration, which is specified in the SMS and after that it brings it down. The SMS format is shown just as an example and the code at present is not doing all the required validations.

As soon as the interface is up and data connection is established, the MQTT client in amp-device-sdk.js connects to IoT Hub. At this point the device is connected to IoT Hub, listening for a command from the cloud and ready to send response/notification to the cloud.

The code in amp-device-sdk.js publishes all available IP interfaces as soon as the MQTT connection is established. So a quick test of this would be to check the IoT Hub UI for the message count.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IoTHubMessageOverview.png)

## Send/Receive message to/from device

Now we have control over the device. We can bring it online at will. We are now ready to send commands to the device and receive messages from the device. 

Sending and consuming messages on the service side via IoT Hub to device is more complicated than I initially anticipated. We need to use additional Azure services to get it working. 

## Azure Service Bus

This service provides queuing services. Azure allows routing messages from the IoT Hub to queues which can then be consumed by queue consumers like the one we will write below. The following screenshot shows how to create Service Bus.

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

Now we have all the setup done and are ready to resume coding.

To connect to the Azure Service Bus we use the SDK provided by Azure. There is lot of code in the SDK to figure out what protocol is used to communicate with IoT Hub. The options are HTTP and AMQP. 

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

The following snippet shows how to receive the messages from IoT Hub. However, the snippet gets you only one message at a time. You need to run the below code in a loop to get messages. I couldn't figure out a way to receive messages as a stream. I understand that it may be possible to route message automatically to other services in Azure but if I need to write my custom consumer, I have no option but to poll in a tight loop. The code in c2dPublisher.js polls every 5 second.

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

I will be honest that the network status of a device from Aeris AerPort system may not be accurate in some edge cases when the device disconnects abruptly. In such cases relying on AerPort status alone may lead to cases where the application may remain disconnected instead of shouldertapping the device. To overcome this we build some intelligence in the service. We use status from AerPort and also timely ACKs from the device to find out if the device is in a session. If not, we use shouldertap to wake up the device. Here is how it is being done in this project (refer to c2dPublisher.js):

* **sendMessage**: Publish message on IoT Hub and also put an entry in the cache with index as deviceId and current time. It also starts a 10 second timer and waits for ACK from the device.
* **processMessage**: Receives message from ServiceBus. As soon as it receives the message it deletes the entry corresponding to the device from the cache.
* **sendShoulderTap**: This is invoked once the timer set in sendMessage expires. This method uses network status from AerPort and timely ACK from device to determine if the device is in a data session and connected to IoT Hub.



***

[>>>Test E2E solution](https://github.com/aerisiot/azure-shouldertap-js/wiki/Test-E2E-solution)
