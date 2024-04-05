I always use ARDUINO to compile so my knowledge is restricted to that.<br>
In the sketchbook you need to make a directory with the same name as the .ino file so first you look in the available files for p.e. ESP32-CAM-v1_4.ino and the directory name is in this case ESP32-CAM-v1_4. In this directory yoy copy the files.<br>
The settings you need are:<br>
![ide_settings](https://github.com/patience4711/ESP32-CAMERA/assets/12282915/0f68862f-2f77-49fc-a9ba-198af880e7c1)<br><br>

Now you should be able to compile. When this succeeds you can upload the software to the board. <br>
boot the board with the following wiring:<br>
![programming](https://github.com/patience4711/ESP32-CAMERA/assets/12282915/feea2b10-8e00-4809-bee0-8fd6c9050c44)<br>
The serial monitor shows a message "waiting for upload". Click the upload button and watch the oploading process.

