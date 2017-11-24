#Potentiometer

## INTRO
Equipment:
- Arduino board
- Potentiometer
- Wire cables
- Breadboard

Wiring:
![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/01_Potentiometer/intro/sketch/intro_potentiometer_bb.jpg)

Connect Middle potentiometer's leg to Arduino analog pin. Arduino analog pins can read range of voltage (0 - 5v) as int range 0 - 1024.

Start serial in setup mode:
```
Serial.begin(9600);
```
and read analog value:
```
int read = analogRead(pin);
```

By this way, you can catch watch is actual voltage on potentiometer's middle leg.

## LED
Equipment:
- Arduino board
- Potentiometer
- Wire cables
- Breadboard
- Red LED
- Green LED
- Yellow LED
- 3 x 220om resistor

Wiring:
![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/01_Potentiometer/LED/sketch/intro_potentiometer_led_bb.jpg)
Remember that longer LED leg is + and shorter is -

We gonna try out potentiometer in practice by lighting specific LED.
After connecting LED+resistor to Arduino digital pin we are ready to light LED.

```
digitalWrite(pin, HIGH);
```
will light your LED.

Just rember to turn other light off:
```
digitalWrite(red, HIGH);
digitalWrite(yellow, LOW);
digitalWrite(green, LOW);
```