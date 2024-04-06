I always use ARDUINO to compile so my knowledge is limited to that.<br>
In the sketchbook you need to make a directory with the same name as the .ino file so first you look in the available files for p.e. **ESP32-CAM-v1_4.ino** and the directory to make has the name in this case **ESP32-CAM-v1_4**. In this directory you copy all the files.<br>
For the compilation, the settings you need are:<br><br>
![ide_settings](https://github.com/patience4711/ESP32-CAMERA/assets/12282915/0f68862f-2f77-49fc-a9ba-198af880e7c1)<br><br>

Now you should be able to compile. When this succeeds you can upload the software to the board. <br>
Boot the board with the following wiring:<br>
![programming](https://github.com/patience4711/ESP32-CAMERA/assets/12282915/21a3e8b5-8401-41f6-865f-aa5bd6c7cbcf)
<br>
The serial monitor shows a message "waiting for upload". Click the upload button and watch the uploading process.<br>
After that remove the connection gpio0 --> gnd and reboot.
