# RGB LED

## INTRO
Equipment:
- Arduino board
- RGB LED (or RGB LED module)
- 3x 1k resistor
- Breadboard
- Wire cables

Wiring:
![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/02_RGB_LED/intro/sketch/RGB_LED_bb.jpg)

RGB LED is 3 color LED light with common cathode.
You can see that on this pinout schematic:
![Image](https://www.mbeckler.org/microcontrollers/rgb_led/led_pinout.png)

If you use just RGB LED you need to attach a 1k resistor to every anode. If you use RGB LED module you can leave this step (module includes resistors).
Setup:
```
#define red 5
#define green 6
#define blue 7

void setup(){
 pinMode(red, OUTPUT);
 pinMode(green, OUTPUT);
 pinMode(blue, OUTPUT);
}
```
To light single color:
```
digitalWrite(red, HIGH);
```
If you use RGB light in your circuit remember to keep of unused lights:
```
digitalWrite(red, HIGH);
digitalWrite(green, LOW);
digitalWrite(blue, LOW);
```
You can also try turn on 2 or 3 colors at once:
```
digitalWrite(red, HIGH);
digitalWrite(green, LOW);
digitalWrite(blue, HIGH);
```