
# Active
Equipment:
- Arduino Uno
- 220om resistor
- 1k resistor
- button
- Active buzzer
- Wires

Wiring:

![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/03_buzzer/active/sketch/Active_buzzer_bb.jpg)

An active buzzer is a simple element that makes a sound when connected to the power supply.

# Passive
Equipment:
- Arduino Uno
- 220om resistor
- Passive buzzer
- Wires

Wiring:
![Image](https://raw.githubusercontent.com/mishaszu/arduino_projects/master/03_buzzer/passive/sketch/Passive_buzzer_bb.jpg)

To make sound with passive buzzer you need to play sound by time period.
To calculate period and play it with *delayMicroseconds* you need to:
1. find out sound Hz value
2. (1/hz value)/1000000
3. active buzzer with *digitalWrite(buzzer, HIGH)* by 0.5 period value and *digitalWrite(buzzer, LOW)* by another 0.5.

Example:
```
digitalWrite(pin, HIGH);
delayMicroseconds(tone/2);
digitalWrite(pin, LOW);
delayMicroseconds(tone/2)
```

To make a sound play for some duration (otherwise, the sound is played so quick you can almost can't hear it) you have to wrap playing sound with some loop.
```
int time = 0;
while(time < duration) {
  digitalWrite(pin, HIGH);
  delayMicroseconds(C/2);
  digitalWrite(pin, LOW);
  delayMicroseconds(C/2);
  time++;
}
```