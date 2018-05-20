The Volrov Raspberry Pi 3 kit comes with a Micro SD card that contains the NOOBS software which include image of Raspbian OS. Though the NOOBS installer is self explanatory, you may refer [this link](https://www.raspberrypi.org/documentation/installation/noobs.md) to get the step by step instruction.

We need to install the following software on the Pi to get started:

# usb-modeswitch

We are using a USB modem for this project. We need usb-modeswitch to switch the mode from storage device to modem. There are a number of sites like https://www.thefanclub.co.za/how-to/how-setup-usb-3g-modem-raspberry-pi-using-usbmodeswitch-and-wvdial that suggest installing wvdial, ppp etc to get the modem working. However, for Huawei E372 it is not needed. This is covered in the Device Connectivity section in more detail.

$> sudo apt-get install usb-modeswitch

# Gammu

This library provide APIs and CLI to interact with the modem for functions like SMS and voice calls. There is a debian package available which makes the installation easy. https://wammu.eu/download/gammu/. We will use Gammu to receive the  shouldertap SMS.

$> sudo apt-get install gammu

$> gammu getallsms

# NodeJS

We are using the JavaScript programming language to develop the solution. We need NodeJS on the Pi to run the code. While it is possible to install just NodeJS, I would recommend installing [NVM](https://github.com/creationix/nvm) (Node Version Manager) tool that in turn can be used to install the NodeJS. NVM allows you to install multiple versions of NodeJS and also easily change versions. 

$> wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash

$> command -v nvm

$> nvm install node


***

[>>>Provision connectivity](https://github.com/aerisiot/azure-shouldertap-js/wiki/Provision-connectivity)