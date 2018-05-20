
We will create an E2E solution and will cover following:
* [Setup device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Setup-device) - Installing the required tools and libraries
* [Provision Connectivity](https://github.com/aerisiot/azure-shouldertap-js/wiki/Provision-connectivity) - Provision the device in AerPort platform
* [Register device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Register-device) - Register the device in the Azure IoT Hub
* [Connect device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Connect-device) - Connect the device using a USB Modem
* [Integrate device with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-device-with-IoT-platform) - Connect the device to the Azure IoT Hub
* [Integrate service with IoT platform](https://github.com/aerisiot/azure-shouldertap-js/wiki/Integrate-service-with-IoT-platform) - Connect the service to the Azure IoT Hub
* [Test E2E solution](https://github.com/aerisiot/azure-shouldertap-js/wiki/Test-E2E-solution) - Verify the end-to-end solution
* [Conclusion](https://github.com/aerisiot/azure-shouldertap-js/wiki/Conclusion) - Summarize key learnings


Before we begin lets also identify the specific use case solution that we will create to make this whole exercise more meaningful. Lets say I want to get a temperature reading from the device. The challenge is that I don't know if my device is online and connected. So I want a mechanism to wake up the device and connect to the platform so that I can send the command to get temperature. When the command reaches the device, we want the device to query the temperature reading and send the temperature reading to the platform to be eventually consumed by the service.

Now that we have the problem statement, lets get going and build the solution.


***

[>>>Setup device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Setup-device)