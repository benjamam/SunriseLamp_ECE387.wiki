![](https://github.com/benjamam/SunriseLamp_ECE387/blob/master/PhotosForWiki/SunriseClock_bb.jpg)

***

**`LCD Display`**

The LCD Display is comprised of the backlight, contrast, and digital bus circuits.

The backlight circuit is wired as follows: pin 16 to ground and pin 15 to +5V.

The contrast circuit is wired as follows: one side of the potentiometer to +5V, the other side of the potentiometer to ground, the middle of the potentiometer to pin 3, pin 1 to ground, pin 2 to +5V.

The bus data lines are wired as follows: pin 5 to ground, pin 4 to pin 7 of the Arduino (brown wire), pin 6 to pin 8 of the Arduino (white wire), pin 14 to pin 12 of the Arduino (orange wire), pin 13 to pin 11 of the Arduino (yellow wire), pin 12 to pin 10 of the Arduino (green wire), and pin 11 to pin 9 of the Arduino (blue wire).

***

**`DS1307`**

The DS1307 Real Time Clock only requires 4 pins. 5V goes to 5V, ground goes to ground, SCL is the i2c clock pin and goes to the SCL pin of the Arduino (green wire), SDA is the i2c data pin and goes to the SDA pin of the Arduino (yellow wire).

***

**`Push Buttons`**

Push buttons connect a circuit when they are pushed down. Connect a 100 Ohm resistor from +5V to one leg of the button. Between this resistor and the button, connect a wire to pins 3 and 4 respectively of the Arduino (purple wires). Then connect the other leg to ground.

***

**`LED`**

The LED is extremely easy to wire. Connect the anode to pin 2 of the Arduino (orange wire). Connect the cathode to ground.