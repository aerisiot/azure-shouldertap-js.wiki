# What Problem We Are Solving

Connecting an IoT device to the cloud to send/receive data is only a part of the problem. The bigger problem is how to do it with the following constraints:

* **Battery life** : The typical lifespan of IoT devices is around 10+ years. Everything possible must be done to save power to enhance the life of the device and, if not managed properly, network connection could be the biggest cause of battery drain.
* **Management** : Devices and applications evolve. Static rules to periodically wake up the device to connect to the cloud is a good start but there is a need for services in the cloud to be able to manage device connectivity for evolving application needs without downloading whole new firmware on to the device.
* **Security** : Managing devices remotely should not compromise security.

So the problem at hand is to management device's network connectivity from the cloud in a secure way to optimize battery life.


# How We Are Solving It

A common design pattern in IoT solutions is "shoulder tap", which primarily involves sending an SMS to the device to instruct the device to establish a data session. Once the data session is established the device communicates with the service in the cloud. Lets see how we can solve the problem with the given constraints:

* As one of the largest IoT operators in the world, Aeris provides a Secure SMS infrastructure that can deliver the SMS securely to the device. Aeris does not allow other non-Aeris devices or service to send SMS to devices on the Aeris network. This addresses the security aspect.
* The capacity of one SMS is 140 8-bit bytes or 160 7-bit characters. Services in the cloud can use this capacity to include additional information to manage the device effectively. For example:
    * 8 byte network timestamp can be included to allow device to make intelligent decisions on validity of commands from services. You can save 4 bytes if seconds resolution is acceptable.
    * 2 byte duration can be included to instruct the device to keep the packet session open for the given duration.
    * In addition, services can include the credentials/tokens in the SMS that can be validated on the device and can be used by the device subsequently to connect to services in the cloud. The secure-pubsub﻿ project demonstrates how to use SMS for secure bootstraping.
    * It is important to include a checksum that can be used by the device to verify the integrity of the payload.
* To save battery life the device must not act on every SMS. Rather it should intelligently decide when to back off and for how long. Some of this behavior can be altered by commands from the service.

In this project we will demonstrate how to send a shoulder tap SMS using the AerFrame service provided by Aeris and how to process it on the device side to control the data session. In addition, the project demonstrates how to use AerPort APIs to fetch current network status to find if device is in a packet session and make intelligent decisions in the cloud. For simplicity the project assumes that cellular is the only connectivity available. The solution can be easily extended to control other interfaces like Wifi or Bluetooth.

The project uses Azure IoT Hub to demonstrate an E2E solution and includes both server-side and client-side code for reference.


# What We Need For This Project

Main Components

* Raspberry Pi 3 Model B
* Huawei E372 Modem
* Aeris NEO 2G/3G SIM card
* Azure cloud services account

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/PiWithModem.jpeg)


***

[>>>Introduction](https://github.com/aerisiot/azure-shouldertap-js/wiki/Introduction)