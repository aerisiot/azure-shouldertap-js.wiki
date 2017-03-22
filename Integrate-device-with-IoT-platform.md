Now we have the connectivity, lets connect IoT device to Azure IoT Hub. IoT Hub support multiple protocols (MQTT, AMQP, HTTP) that device can use to connect to IoT Hub. We will use MQTT because not just that it is ideal for IoT device but also because it is hot now a days. Good to learn a new skill..Right? There are 2 ways to connect to IoT hub:

1. **Using Azure IoT Hub SDK** - Azure provide high level SDKs for different languages. https://github.com/Azure/azure-iot-sdks
1. **Use off the shelf MQTT client to connect to Azure IoT Hub** - This avoids lockin and allows you to switch to other IoT clouds like AerCloud, Google IoT or AWS IoT. We will go with this option as it is difficult too.

We will use mqtt.js (https://github.com/mqttjs/MQTT.js). You need following details to connect to IoT Hub.
* **clientId** - This is used by IoT Hub to identify the device
* **username** - Id issued by IoT Hub that should be used to connect to MQTT (This is the connection string we captured in register device / view device section)
* **password** - Token to be passed to authenticate user against MQTT. To generate the token we need following:
    * **resourceUri** - Identifies the device within IoT Hub
    * **signingKey** - Shared secret issued by IoT Hub that should be used to sign the token (This the primary key we captured in register device / shared access policy section)
    * **policyName** - Policy corresponding to shared secret key (We will use device policy for this)

If you want to quickly test connection to IoT Hub before writing code you may refer to following link that shows how to use MQTTBox to connect to IoT Hub.
https://blog.spectologic.com/2016/12/08/direct-methods-and-mqtt-box-in-action/

Following snippet from amp-device-sdk.js shows how to connect to IoT Hub via MQTT:

    // Function to generate Token available from IoT Hub documentation
    var generateSasToken = function(resourceUri, signingKey, policyName, expiresInMins) {
        resourceUri = encodeURIComponent(resourceUri);
     
        // Set expiration in seconds
        var expires = (Date.now() / 1000) + expiresInMins * 60;
        expires = Math.ceil(expires);
        var toSign = resourceUri + '\n' + expires;
     
        // Use crypto
        var hmac = crypto.createHmac('sha256', new Buffer(signingKey, 'base64'));
        hmac.update(toSign);
        var base64UriEncoded = encodeURIComponent(hmac.digest('base64'));
     
        // Construct autorization string
        var token = "SharedAccessSignature sr=" + resourceUri + "&sig="
        + base64UriEncoded + "&se=" + expires;
        if (policyName) token += "&skn="+policyName;
        console.log("Token = " + token);
        return token;
    };
     
    var mqttOptions = {
      'clientId': device.deviceId,
      'username': mqttHost + '/' + device.deviceId + '/DeviceClientType=azure-iot-device%2F1.1.0-dtpreview&api-version=2016-09-30-preview',
      'password': generateSasToken(tokenPolicy.resourceUri, tokenPolicy.signingKey, tokenPolicy.policyName, 60)
    }
     
    //Connect to MQTT
    var _mqttClient = mqtt.connect(MQTT_URL, {
      username: mqttOptions.username,
      password: mqttOptions.password,
      clientId: mqttOptions.clientId
    });
     
     
    // If the connection is successful, you will see the message on console.
    _mqttClient.on('connect', function(connack) {
      console.log("Connected to MQTT", connack);
    });
     
     
    _mqttClient.on('error', function(error) {
      console.log("Error from mqtt client", error);
    });

MQTT is pub/sub protocol. Now that we are connected, we now need to figure out the topics to publish/subscribe. IoT Hub impose certain topic patterns to send messages from device to cloud and vice-versa. Following should help:

* Device to Cloud
    * **Topic Pattern**: "devices/<device-id>/messages/events/<property>"
    * **Purpose**: To send messages/events from device to cloud
    * **Note**: <property> can be any string that can be used to classify messages on the cloud.	
* Cloud to Device
    * **Topic Pattern**: "devices/<device-id>/messages/devicebound/#"
    * **Purpose**: To send messages from cloud to device	
    * **Note**: "#" is wildcard that devices use to subscribe to all messages from cloud. Devices may subscribe to specific topics for eg "devices/<device-id>/messages/devicebound/commands"


Now that we know the topics lets subscribe and publish something. Following snippet from amp-device-sdk.js shows how the device subscribe to messages and as soon as it gets the message it publishes ack.

    var topics: {
      "c2d": "devices/" + device.deviceId + "/messages/devicebound/#",
      "d2c": "devices/" + device.deviceId + "/messages/events/d2c",
      "telemetry": "devices/" + device.deviceId + "/messages/events/telemetry",
      "ack": "devices/" + device.deviceId + "/messages/events/ack"
    };
    _mqttClient.subscribe(topics.c2d, function(error, granted) {
      if (error) {
        throw Error(error);
      }
      if (!granted) {
        throw new Error("Unauthorized to receive");
      }
      _mqttClient.on('message', function(topic, message) {
        console.log('MQTT: received on topic %s, message %s', topic, message);
        if (callback) {
          callback(message.toString());
        }
        var payload = {
          "op": "ack",
          "ts": Date.now()
        };
        _mqttClient.publish(topics.ack, JSON.stringify(payload), function() {
          console.log("Published ack");
        });
      });
    });

The code in amp-device-sdk.js was written like a sdk that can be used by applications without worrying about the details. The code in app.js is the code that uses amp-device-sdk.js to create the real application that would respond to get temperature command. 

We cannot test the application completely as we need to create service to send messages to device. I could not figure out how to send messages to device from IoT Hub user interface. So lets work on creating that service in the next section.



***

[>>>Integrate service with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-service-with-IoT-platform)