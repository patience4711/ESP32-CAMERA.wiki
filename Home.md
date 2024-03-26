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
If your device is powered up the first time, you have to connect it to your wifi network. The ESP-CAM will start an AP and via this AP you can provide the wifi credentials to the device.<br>
- Open the network settings on a pc/laptop/smartphone and connect to a network 'ESP-CAMERA'. When prompted for a passwd this is 123456789. When connected, open a webbrowser and go to '192.168.4.1 Now you'l get a form where you can fill-up your wifi credentials.
admin password: This password is needed to access the webinterface of the ESP-ECU. (default 0000).

Follow the on-line instructions, when done your ESP-ECU is connected and you'l know its ip. The led flashes 3 times at reboot, this means that there is a wifi connection. Now connect your pc/laptop/smartphone back to your wifi. You can browse to the address of the ESP-CAM.
## general settings

You can give your camera a name, handy when you have multiple cams.
You can also set a users password. If someone loggs-in as user, he/she has no access to the settings.

## camera settings
The camera settings are very extensive. The most convenient way to set up the camera properly is:
- Open the stream in a browser on a pc so that you have a large view (ip-of-cam:91/stream)
- Go with another device to ip_of_cam and via the menu to settings. 
- Now you can edit all settings and view the results directly
- when satisfied save the settings.

The interface for the settings has the most obvious settings in the upper part. If you click 'more settings'you'l get the other settings in view.
With so many settings it'l take some time to find out how to get the optimal camera image.

![camsettings](https://github.com/patience4711/ESP32-CAMERA/assets/12282915/32cbc0ff-a92b-4407-8365-0c9fc45293ff)

