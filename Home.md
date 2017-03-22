# What Problem We Are Solving



# How We Are Solving It


A typical IoT solution would require:
* Identifying device
* Registering/Provisioning device
* Provisioning connectivity
* Connecting device
* Integrate device to IoT platform and send/receive messages to/from cloud
* Integrate service to IoT platform and send/receive messages to/from device

How about we build one from end to end today? We will use Azure IoT Hub as the IoT platform and Aeris AerPort platform for connectivity.

Before we begin lets also identify the solution that we will create to make this whole exercise more meaningful. Lets say I want to get temperature reading from my device. The challenge is that I don't know if my device is online and connected. So I want a mechanism to wake up the device and connect to the platform so that I can send the command to get temperature. When the command reaches the device, we want device to query the temperature reading and send to the platform to be eventually consumed by the service.

Now that we have the problem statement, lets get going and build the solution.