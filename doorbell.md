If we check 'doorbell' in the settings we can use the ESP32-CAM as a doorbell.<br>
We can connect a touch button to the esp that triggers an action when touched. 
The only touchpin that works on this board is T6 (gpio14). We can connect a piece of wire connected to it. When we touch that two things will happen:
- the flashled goes on for a predefined time
- a message is sent via mosquitto

if we solder a small piece of copper sheet to the wire we can increase the sensitivity.

Via the serial console we can tweak the time the led will stay on and the sensitivity of the touch function

### sensitivity
This is determined by a variable touch_th. When the sensor is read and the value is below this touch_th, the touch is triggered.
When too sensitive, we can increase this value. In the serial console we can type **setvar;touch_th;55;** to set the value to 55. 

### led on time
The time the led stays on (during which the touch is disarmed) is determined by the value ledon_time (default 20 sec).<br>
In the serial console we can type p.e. **setvar;ledon_time;35;** to set the value to 35 sec.

When we want to save our tweaks we go to the menu, make a fake change and click save.

### mqtt message
We can choose 2 formats currently:
- format 1: {"command":"switchlight","idx\":123,"switchcmd":"On"} for domoticz
- format 2: {"family":"switchupdate",\"idx\":123,"Action":"On"} home assistant 

These jsons can be extended to fit to the needs of various domotica systems