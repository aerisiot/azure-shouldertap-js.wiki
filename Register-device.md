Since we are going to use the Azure IoT hub we need to register the device in Azure. Here are the steps you need to complete in order to provision/register the IoT device. Azure has a lot of documentation and a lot of UI which sometimes gets too confusing. The below steps and screen shots can help you get started quickly.


# Create IoT Hub

Register for an account on Azure. You can get a free Azure account to start with. Once you login you create the IoT Hub.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/CreateIoTHub.png)

# Create Shared access policies for device and service

The shared access keys associated with these policies are used to sign tokens that are eventually used to authenticate against the IoT Hub from device and service. Capture the primary key and connection string as it will be used later.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/IoTHubSharedSecret.png)

# Create Device

Use the Device Profile ID from Aeris AerPort as referred in the provisioning connectivity section. Stick with defaults.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/CreateDevice.png)

# Get Connection String

Capture the Connection string - primary key. We will be using this to connect to IoT Hub.

![](https://github.com/aerisiot/azure-shouldertap-js/blob/master/images/ViewDevice.png)



***

[>>>Connect device](https://github.com/aerisiot/azure-shouldertap-js/wiki/Connect-device)