# What Problem We Are Solving

Connecting a IoT device to cloud to send/receive data is only a part of the problem. The bigger problem is how to do it with following constraints:

* **Battery life** : Typical lifespan of IoT devices is around 10+ years. Everything possible must be done to save power to enhance the life of device and if not managed properly, network connection could be the biggest cause of battery drain.
* **Management** : Devices and applications evolve. Static rules to periodically wake up device to connect to cloud is good start but there is need for services in cloud to be able to manage device connectivity for evolving application needs without downloading whole new firmware on to the device.
* **Security** : Managing devices remotely should not compromise security.

So the problem at hand is to management device's network connectivity from cloud in a secure way to optimize battery life.


# How We Are Solving It

A common design pattern in IoT solutions is "shoulder tap", which primarily involves sending a SMS to the device to instruct the device to establish data session. Once the data session is established the device communicates with the service in cloud. Lets see how we can solve the problem with the given constraints:

* As one of the largest IoT operators in the world, Aeris provides a Secure SMS infrastructure that can deliver the SMS securely to the device. Aeris does not allow other non-aeris devices or service to send SMS to devices on Aeris network. This addresses the security aspect.
* The capacity of one SMS is 140 8-bit bytes or 160 7-bit characters. Services in cloud can use this capacity to include additional information to manage the device effectively. For eg:
    * 8 byte network timestamp can be included to allow device to make intelligent decisions on validity of commands from services. You can save 4 bytes if seconds resolution is acceptable.
    * 2 byte duration can be included to instruct the device to keep the packet session open for the given duration.
    * In addition, services can include the credentials/tokens in the SMS that can be validated on the device and can be used by device subsequently to connect to services in the cloud. secure-pubsub﻿ project demonstrate how to use SMS for secure bootstraping.
    * It is important to include checksum that can be used by device to verify the integrity of the payload.
* To save battery life the device must not act on every SMS. Rather it should intelligently decide when to backoff and for how long. Some of this behavior can be altered by commands from service.

In this project we will demonstrate how to send shoulder tap SMS using AerFrame service provided by Aeris and how to process it on the device side to control the data session. In addition, the project demonstrates how to use AerPort APIs to fetch current network status to find if device is in packet session and make intelligent decisions in the cloud. For simplicity the project assume that cellular is the only connectivity available. The solution can be easily extended to control other interfaces like Wifi or Bluetooth.

The project uses Azure IoT Hub to demonstrate E2E solution, and include both server side and client side code for reference.


# What We Need For This Project

Main Components

* Raspberry Pi 3 Model B
* Huawei E372 Modem
* Aeris NEO 2G/3G SIM card
* Azure cloud services account

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/PiWithModem.jpeg)


***

[>>>Introduction](https://github.com/aerisiot/azure-shouldertap-js/wiki/Introduction)