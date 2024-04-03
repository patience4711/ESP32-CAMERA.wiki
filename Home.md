## hardware
for this project we need:
- ESPC board (ai thinker) with ov2640 camera
- a USB-to-serial adapter (an FTDI adapter) for the programming
- a powersupply 
- some dupont wires.

![board_1](https://github.com/patience4711/ESP32-CAMERA/assets/12282915/0144ab75-5397-498f-a21f-85575bf2487c)

## Uploading the software
On the internet there is plenty of information about this, google is your best friend.

## Get Started
If your device is powered up the first time, you have to connect it to your wifi network. The ESP-CAM will start an AP and via this AP you can provide the wifi credentials to the device. You can also do this via the serial monitor (please see [serial console](https://github.com/patience4711/ESP32-CAMERA/wiki/serial-console))<br>
via the config portal:<br>
- Open the network settings on a pc/laptop/smartphone and connect to a network 'ESP-CAMERA'. 
- When prompted for a passwd this is 123456789. 
- When connected, open a webbrowser and go to '192.168.4.1 
- Now you'l get a form where you can fill-up your wifi credentials.
- admin password: This password is needed to access the webinterface of the ESP-ECU. (default 0000).

Next follow the on-line instructions, when done your ESP-ECU is connected and you'l know its ip. The led flashes 3 times at reboot, this means that there is a wifi connection. Now connect your pc/laptop/smartphone back to your wifi. You can browse to the address of the ESP-CAM.

## general settings
You can give your camera a name, handy when you have multiple cams.
You can also set a users password. If someone loggs-in as user, he/she has no access to the settings.

## ip address forwarding
The ESP32-CAM main ui is on default port 80 while the settings and image stream are on port 90 and 91. If you want to if you want to access the camera from outside the network you need to set port forwarding in your browser. If you do that so that the last numbers of the external ports are 80, 90 and 91 :<br>
- intern port 80 ---> extern port 3380 or any other number ending with 80
- intern port 90 ---> extern port 3390 (optional if you want to change the settings from remote)
- intern port 91 ---> extern port 3391
it will work fine. 
