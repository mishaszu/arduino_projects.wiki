## INTRO
Equipment:
- Arduino board
- RGB LED (or RGB LED module)
- 3 x 1k resistor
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

## Buttons
Equipment:
- Arduino board
- RGB LED (or RGB LED module)
- 6 x 1k resistor
- 3 x buttons
- Breadboard
- Wire cables

Wiring:
![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/02_RGB_LED/buttons/sketch/RGB_LED_buttons_bb.jpg)

While clicking button left and lights are connected.
Remember to attach 1k resistor to button.
Setup:
```
#define red 13
#define green 11
#define blue 10
#define redButton 7
#define greenButton 6
#define blueButton 5

void setup(){
  pinMode(red, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(blue, OUTPUT);

  pinMode(redButton, INPUT);
  pinMode(greenButton, INPUT);
  pinMode(blueButton, INPUT);
}
```
We want to turn on light when light's button is pushed.
To do that we need to read button value, we gonna do that for every button:
```
  int readRed = digitalRead(redButton);
  int readGreen = digitalRead(greenButton);
  int readBlue = digitalRead(blueButton);
```
Now we can light LED if button is clicked (and turn of if unclicked):
```
  if(readRed){
    digitalWrite(red, HIGH);
  } else {
    digitalWrite(red, LOW);
  }
```