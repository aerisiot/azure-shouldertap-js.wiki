Now that the device and connectivity is ready, lets marry them. To do that you will need a modem. I used unlocked Hwawei E372 Modem (http://www.4gltemall.com/3g-42mbps-usb-modem-huawei-e372.html). The SIM will go into the modem and modem will be connected to IoT device. Following picture illustrate this.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/PiWithModem.jpeg)

Once we plugin the device we can check the connectivity status on neo portal. Following screenshot illustrates this.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/DeviceDiags.png)

To have the device connect to Azure IoT Hub we need to start the data connection on the IoT device. Following section shows the steps:

## Check wwan0 interface (ifconfig)

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/InitialIfConfig.png)

## Configure wwan0 interface

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/Wwan0Config.png)

## Bring up interface. 

Test ping (Remember to disable other networks to make sure you are testing the cellular interface)

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IfupWwan0.png)

## Check wwan0 interface (ifconfig). 

Congratulations...our Thing is now part of Internet!

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/FinalIfconfig.png)

**Note: If you are connected to Pi via SSH and if your ssh connection breaks after bringing up wwan0 interface**, check the route table (route -n) and remove the default route entry for wwan0 with metrics 0. This happened to me few times.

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


If this is consistent problem for you then you can consider adding the command to delete the route in your wwan0 interface config like below. However, remember that if wwan0 is the only interface then this will have its side effects.


    pi@raspberrypi:~ $ cat /etc/network/interfaces.d/wwan0_bak
    iface wwan0 inet dhcp
        pre-up echo -ne 'AT^NDISDUP=1,1,"aer.aerisapn.net"'>/dev/ttyUSB0
        post-up route del default wwan0


***

[>>>Integrate device with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-device-with-IoT-platform)