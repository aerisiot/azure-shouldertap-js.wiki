Now that our E2E solution is complete, let's see how it looks overall.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/E2E-Solution%20Copy.png)

## Running the software on device

Running the software on the Pi is easy since we have already done all the tools setup. Just fetch the code (use git to clone from github or scp to Pi) and run

$> cd amp-device-sdk-js

$> node app.js 

    pi@raspberrypi:~/dev/team5/client/amp-device-sdk-js $ node app.js
    [2017/03/20 02:22:10.872] [LOG]   Application to report temperature started...
    [2017/03/20 02:22:11.574] [LOG]   Started sms listener
    [2017/03/20 02:24:58.296] [LOG]   New SMSes =  [ { smsc: '+14083875021',
        date: 2017-03-20T02:24:51.000Z,
        coding: 'Default GSM alphabet (no compression)',
        remote: '+14083875021',
        status: 'UnRead',
        content: '5,1' } ]
    [2017/03/20 02:24:58.336] [LOG]   Started timer to disconnect after 300000 ms
    [2017/03/20 02:25:06.152] [LOG]   Connected to WWAN0
    [2017/03/20 02:25:06.348] [LOG]   Connected to MQTT Packet {
      cmd: 'connack',
      retain: false,
      qos: 0,
      dup: false,
      length: 2,
      topic: null,
      payload: null,
      sessionPresent: false,
      returnCode: 0 }
    [2017/03/20 02:25:06.398] [LOG]   MQTT: send on topic devices/AMP-device/messages/events/telemetry, message {"op":"ipInterfaces","ts":1489976706398,"data":[{"interface":"eth0","link":"ethernet","address":"b8:27:eb:ea:f6:61","ipv6_address":"fe80::2591:5550:6e84:ab52/64","up":true,"broadcast":true,"multicast":true},{"interface":"lo","link":"local","ipv6_address":"::1/128","ipv4_address":"127.0.0.1","ipv4_subnet_mask":"255.0.0.0","up":true,"running":true,"loopback":true},{"interface":"wlan0","link":"ethernet","address":"b8:27:eb:bf:a3:34","broadcast":true,"multicast":true},{"interface":"wwan0","link":"ethernet","address":"f2:5e:a2:04:3d:8e","ipv6_address":"fe80::1227:6cdc:3075:53cf/64","ipv4_address":"10.133.166.102","ipv4_broadcast":"10.133.166.103","ipv4_subnet_mask":"255.255.255.252","up":true,"broadcast":true,"running":true,"multicast":true}]}
    [2017/03/20 02:25:08.415] [LOG]   MQTT: received on topic devices/AMP-device/messages/devicebound/%24.mid=b2187af4-eddb-4f75-aa0a-a91d53019c73&%24.to=%2Fdevices%2FAMP-device%2Fmessages%2Fdevicebound&iothub-ack=full, message {"op":"getTemp","ts":123123123}
    [2017/03/20 02:25:08.419] [LOG]   MQTT: send on topic devices/AMP-device/messages/events/d2c, message {"op":"tempResp","ts":1489976708418,"data":{"value":45.07322477999294,"unit":"K"}}
    [2017/03/20 02:25:08.422] [LOG]   Published ack
    [2017/03/20 02:25:39.626] [LOG]   MQTT: received on topic devices/AMP-device/messages/devicebound/%24.mid=e7dca2f4-d776-4ab8-8423-c01785a362af&%24.to=%2Fdevices%2FAMP-device%2Fmessages%2Fdevicebound&iothub-ack=full, message {"op":"getTemp","ts":123123123}
    [2017/03/20 02:25:39.628] [LOG]   MQTT: send on topic devices/AMP-device/messages/events/d2c, message {"op":"tempResp","ts":1489976739628,"data":{"value":17.605505773713013,"unit":"K"}}
    [2017/03/20 02:25:39.630] [LOG]   Published ack
    [2017/03/20 02:29:58.341] [LOG]   Received disconnecting_wwan0 event
    [2017/03/20 02:29:58.390] [LOG]   MQTT: send on topic devices/AMP-device/messages/events/telemetry, message {"op":"ipInterfaces","ts":1489976998390,"data":[{"interface":"eth0","link":"ethernet","address":"b8:27:eb:ea:f6:61","ipv6_address":"fe80::2591:5550:6e84:ab52/64","up":true,"broadcast":true,"multicast":true},{"interface":"lo","link":"local","ipv6_address":"::1/128","ipv4_address":"127.0.0.1","ipv4_subnet_mask":"255.0.0.0","up":true,"running":true,"loopback":true},{"interface":"wlan0","link":"ethernet","address":"b8:27:eb:bf:a3:34","broadcast":true,"multicast":true},{"interface":"wwan0","link":"ethernet","address":"f2:5e:a2:04:3d:8e","ipv6_address":"fe80::1227:6cdc:3075:53cf/64","ipv4_address":"10.133.166.102","ipv4_broadcast":"10.133.166.103","ipv4_subnet_mask":"255.255.255.252","up":true,"broadcast":true,"running":true,"multicast":true}]}
    [2017/03/20 02:30:00.515] [LOG]   Disconnected WAN0


## Running the software in cloud
Running the software in the cloud is also easy. All you need is to start a VM, install NVM and NodeJS similar to what we did on the Pi, and start the app. The app today sends one get temperature message every 30 seconds. The message format in either direction is JSON.

$> cd amp-service-js

$> node service.js

    bash-3.2$ node service.js
    [2017/03/19 19:24:07.867] [LOG]   Service to get temperature started...
    [2017/03/19 19:24:08.222] [LOG]   Press any key to exit
    [2017/03/19 19:24:38.415] [LOG]   Sending message: {"op":"getTemp","ts":123123123}
    [2017/03/19 19:24:38.536] [LOG]   send status: MessageEnqueued
    [2017/03/19 19:24:48.964] [LOG]   IP Address = undefined, isInValidIpSession = false
    [2017/03/19 19:24:48.964] [LOG]   Sending shoulder tap message to device as SMS via AerFrame
    [2017/03/19 19:25:08.237] [LOG]   Sending message: {"op":"getTemp","ts":123123123}
    [2017/03/19 19:25:08.308] [LOG]   send status: MessageEnqueued
    [2017/03/19 19:25:18.677] [LOG]   IP Address = 10.133.166.102, isInValidIpSession = true
    [2017/03/19 19:25:21.674] [LOG]   Message from device  {"op":"ack","ts":1489976708422}
    [2017/03/19 19:25:24.570] [LOG]   Message from device  {"op":"tempResp","ts":1489976708418,"data":{"value":45.07322477999294,"unit":"K"}}
    [2017/03/19 19:25:28.659] [LOG]   Message from device  {"op":"ipInterfaces","ts":1489976706398,"data":[{"interface":"eth0","link":"ethernet","address":"b8:27:eb:ea:f6:61","ipv6_address":"fe80::2591:5550:6e84:ab52/64","up":true,"broadcast":true,"multicast":true},{"interface":"lo","link":"local","ipv6_address":"::1/128","ipv4_address":"127.0.0.1","ipv4_subnet_mask":"255.0.0.0","up":true,"running":true,"loopback":true},{"interface":"wlan0","link":"ethernet","address":"b8:27:eb:bf:a3:34","broadcast":true,"multicast":true},{"interface":"wwan0","link":"ethernet","address":"f2:5e:a2:04:3d:8e","ipv6_address":"fe80::1227:6cdc:3075:53cf/64","ipv4_address":"10.133.166.102","ipv4_broadcast":"10.133.166.103","ipv4_subnet_mask":"255.255.255.252","up":true,"broadcast":true,"running":true,"multicast":true}]}
    [2017/03/19 19:25:38.237] [LOG]   Sending message: {"op":"getTemp","ts":123123123}
    [2017/03/19 19:25:38.322] [LOG]   send status: MessageEnqueued
    [2017/03/19 19:25:42.176] [LOG]   Message from device  {"op":"ack","ts":1489976739630}
    [2017/03/19 19:25:45.098] [LOG]   Message from device  {"op":"tempResp","ts":1489976739628,"data":{"value":17.605505773713013,"unit":"K"}}
    [2017/03/19 19:25:48.241] [LOG]   Not sending shouldertap as device is in session
    bash-3.2$



***

[>>>Conclusion](https://github.com/aerisiot/azure-shouldertap-js/wiki/Conclusion)