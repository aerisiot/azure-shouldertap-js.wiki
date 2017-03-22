
We will create a E2E solution and will cover following:
* [Setup device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Setup-device) - Installing required tools and libraries
* [Provision Connectivity](https://github.com/aerisiot/azure-shouldertap-js/wiki/Provision-connectivity) - Provision device in AerPort platform
* [Register device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Register-device) - Register device in Azure IoT Hub
* [Connect device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Connect-device) - Connect device using USB Modem
* [Integrate device with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-device-with-IoT-platform) - Connect device to Azure IoT Hub
* [Integrate service with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-service-with-IoT-platform) - Connect service to Azure IoT Hub
* [Test E2E solution](https://github.com/aerisiot/azure-shouldertap-js/wiki/Test-E2E-solution) - How to test the E2E solution
* [Conclusion](https://github.com/aerisiot/azure-shouldertap-js/wiki/Conclusion) - Key learnings


Before we begin lets also identify the solution that we will create to make this whole exercise more meaningful. Lets say I want to get temperature reading from the device. The challenge is that I don't know if my device is online and connected. So I want a mechanism to wake up the device and connect to the platform so that I can send the command to get temperature. When the command reaches the device, we want device to query the temperature reading and send to the platform to be eventually consumed by the service.

Now that we have the problem statement, lets get going and build the solution.


***

[>>>Setup device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Setup-device)