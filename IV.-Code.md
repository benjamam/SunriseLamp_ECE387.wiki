# Libraries

Both the DS1307 and LCD display came with built in libraries, which made interacting with these components much easier.

## LiquidCrystal

This is the built in library for interacting with LCD Displays. Some useful functions it contained were:
* 	`LiquidCrystal lcd(7,8,9,10,11,12);` - initializes an lcd display using pins 7-12
* 	`lcd.begin(int columns, int rows)` – sets how many rows and columns the LCD display has
* 	`lcd.print(“message here”)` – prints messages to the LCD display
* 	`lcd.setCursor(int column, int row)` – sets the cursor/determines where to print messages on the LCD

## RTClib
* 	`RTC_DS1307 rtc;` - initializes a real time clock
* 	`DateTime now = rtc.now()` – creates DateTime object set to the current time and date
* 	`rtc.adjust(DateTime(F(__DATE__), F(__TIME__)))` – sets rtc time to current time and date to begin the sketch
* 	`now.hour()` – returns real time hour
* 	`now.minute()` – returns real time minute


***

# Code Logic

Below is the logic of the entire project broken down.

### Displaying Current Time
I wrote a method called `displayCurrentTime(DateTime now)` which prints the current time to the LCD display. I needed to display the current time in many different places of my code, so I thought it would be easier to create a method that would do this. 

### Displaying and Changing Alarm Time
Unlike current time, where I could easily make a call to `now.hour()` or `now.minute()`to find current time and then print it onto the LCD display, I needed the alarm time to be easily changeable. I decided to make the alarm hour and minute integers that would be increased or decreased upon button presses. The functions to increment and decrement the alarm time  are called `incrementAlarmTime()` and `decrementAlarmTime()`. They are only called if the corresponding button is pressed.

### Triggering the Alarm
I decided that I wanted my LED light to begin turning on 15 minutes before the alarm time. There were two cases that I had to consider: 
* `if((alarmHour == now.hour()) && ((alarmMinute-now.minute()) == 15))` 
* `else if(((alarmHour-now.hour()) == 1) && ((now.minute()-alarmMinute) == 45))`

### Turning on the LED
LEDs are not like standard light bulbs that turn on slowly the more voltage that is applied. LEDs require pulse-width modulation (PWM) in order to change brightness levels. By turning on the LED on and off very quickly, you can control the brightness. 

Arduino contains its own method for PWM, using the analogWrite() function with an integer from 0-255. However, I found that this function gave me inconsistent results and did not offer as much control as I would’ve liked in my alarm clock. After searching across the web, I found example code of someone who had written his own PWM  function with 1000 levels of brightness instead of the 255 provided by Arduino. I used the basic idea of this code to write my own PWM function as well that keeps the LED on for 30 min. I made minor modifications to his code in order to turn the LED on more quickly, as his code had the LED turning on slowly for over 40 min. After quite a bit of experimenting, I was able to turn the LED on more quickly so it would reach near-peak brightness at the time of the alarm and keep it on for about 30 minutes. 
* `void turnOnLED(DateTime now)`