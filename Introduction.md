
We will create a E2E solution and will cover following:
* [Setup device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Setup-Device) - Installing required tools and libraries
* [Register device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Registering-device) - Register device in Azure IoT Hub
* [Provision Connectivity](https://github.com/aerisiot/azure-shouldertap-js/wiki/Provisioning-Connectivity) - Provision device in AerPort platform
* [Connect device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Connecting-Device) - Connect device using USB Modem
* Integrate device to IoT platform - Connect device to Azure IoT Hub
* Integrate service to IoT platform - Connect service to Azure IoT Hub


Before we begin lets also identify the solution that we will create to make this whole exercise more meaningful. Lets say I want to get temperature reading from the device. The challenge is that I don't know if my device is online and connected. So I want a mechanism to wake up the device and connect to the platform so that I can send the command to get temperature. When the command reaches the device, we want device to query the temperature reading and send to the platform to be eventually consumed by the service.

Now that we have the problem statement, lets get going and build the solution.


***

[>>>Setup device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Setup-device)