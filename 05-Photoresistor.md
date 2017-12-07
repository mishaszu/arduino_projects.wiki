# intro
Equipment:
- Arduino Uno
- Photoresistor (any resistance)
- 220om resistor

![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/05_Photoresitor/intro/sketch/Photoresitor_bb.jpg)

A photoresistor is a resistor that can change self-resistance based on depending on the lighting.
To check value just read voltage from analog pin:
```
analogRead(pin);
```
It should give value in the dark and light environment.

# LED
Equipment:
-Arduino Uno
- Photoresistor (any resistance)
- 2x 220om resistor
- red LED

![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/05_Photoresitor/led/sketch/Photoresitor_with_led_bb.jpg)

We gonna light LED depends on lighting here. First messure voltage with:
```
int read = analogRead(pin);
```
and then set conditions to turn on LED
```
if (read > 300) {
  digitalWrite(led, LOW);
} else {
  digitalWrite(led, HIGH);
}
```