Since we are going to use Azure IoT hub we need to register the device in Azure. Here are the steps you need to complete in order to get provision/register the IoT device. Azure has lot of documentation and lot of UI which sometimes gets too confusing. Below steps and screen can help you get started quickly.


# Create IoT Hub

Register for account on Azure. You can get free Azure account to start with. Once you login you create the IoT Hub.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/CreateIoTHub.png)

# Create Shared access policies for device and service

The shared access keys associated with these policies are used to sign tokens that are eventually used to authenticate against IoT Hub from device and service. Capture the primary key and connection string as it will be used later.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IoTHubSharedSecret.png)

# Create Device

Use the Device Profile ID from Aeris AerPort as referred in the provisioning connectivity section. Stick with defaults.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/CreateDevice.png)

# Get Connection String

Capture the Connection string - primary key. We will be using this to connect to IoT Hub.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/ViewDevice.png)



***

[>>>Connect device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Connect-device)