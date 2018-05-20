Now that the device and connectivity is ready, lets marry them. To do that you will need a modem. I used an unlocked Hwawei E372 Modem (http://www.4gltemall.com/3g-42mbps-usb-modem-huawei-e372.html). The SIM goes into the modem and the modem goes into the IoT device. The following picture illustrates this.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/PiWithModem.jpeg)

Once we plug in the device we can check the connectivity status on the neo portal. The following screenshot illustrates this. Notice that cellular registration is indicated as green but packet data session is not. Please note the APN indicated on the far left. You will need this APN while establishing the data session.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/DeviceDiags.png)

To have the device connect to the Azure IoT Hub we need to start the data connection on the IoT device. The following section shows the steps:

## Verify wwan0 interface present

Use 'ifconfig -a' to show network interfaces and verify the presence of the wwan0 interface.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/InitialIfConfig.png)

## Configure wwan0 interface

Modify the wwan0 interface configuration as indicated. Use the APN you noted above in case it is different from this example.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/Wwan0Config.png)

## Bring up the interface 

Use the 'ifup' command below. Test via ping. Remember to disable other networks to make sure you are testing the cellular interface or use 'ping -I wwan0 x.x.x.x' in order to have ping use the modem interface.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IfupWwan0.png)

## Verify wwan0 interface IP 

Use the 'ifconfig -a' command again to verify the connection and IP address.

Congratulations...our Thing is now part of the Internet!

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/FinalIfconfig.png)

**Note: If you are connected to Pi via SSH and if your ssh connection breaks after bringing up wwan0 interface**, check the route table (route -n) and remove the default route entry for wwan0 with metrics 0. This happened to me a few times.

    pi@raspberrypi:~ $ route -n
    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    0.0.0.0         10.132.152.53   0.0.0.0         UG    0      0        0 wwan0
    0.0.0.0         10.2.230.1      0.0.0.0         UG    202    0        0 eth0
    0.0.0.0         10.2.247.1      0.0.0.0         UG    303    0        0 wlan0
    0.0.0.0         10.132.152.53   0.0.0.0         UG    305    0        0 wwan0
    10.2.230.0      0.0.0.0         255.255.255.0   U     202    0        0 eth0
    10.2.247.0      0.0.0.0         255.255.255.0   U     303    0        0 wlan0
    10.132.152.52   0.0.0.0         255.255.255.252 U     305    0        0 wwan0


If this is a consistent problem for you then you can consider adding the command to delete the route in your wwan0 interface config like below. However, remember that if wwan0 is the only interface then this will have its side effects.


    pi@raspberrypi:~ $ cat /etc/network/interfaces.d/wwan0_bak
    iface wwan0 inet dhcp
        pre-up echo -ne 'AT^NDISDUP=1,1,"aer.aerisapn.net"'>/dev/ttyUSB0
        post-up route del default wwan0


***

[>>>Integrate device with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-device-with-IoT-platform)