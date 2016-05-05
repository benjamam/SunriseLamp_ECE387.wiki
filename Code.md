# Libraries



Both the DS1307 and LCD display came with built in libraries, which made interacting with these components much easier.

## LiquidCrystal

This is the built in library for interacting with LCD Displays. Some useful functions it contained were:
* 	LiquidCrystal lcd(7,8,9,10,11,12); - initializes an lcd display using pins 7-12
* 	lcd.begin(int columns, int rows) – sets how many rows and columns the LCD display has
* 	lcd.print(“message here”) – prints messages to the LCD display
* 	lcd.setCursor(int column, int row) – sets the cursor/determines where to print messages on the LCD

## RTClib
* 	RTC_DS1307 rtc; - initializes a real time clock
* 	DateTime now = rtc.now() – updates the rtc to the current time and date
* 	rtc.adjust(DateTime(F(__DATE__), F(__TIME__))) – sets rtc time to current time and date to begin the sketch
* 	now.hour() – returns real time hour
* 	now.minute() – returns real time minute


***

# Logic

I wrote a method called `displayCurrentTime(DateTime now)` which prints the current time to the LCD display. I needed to display the current time in many different places of my code, so I thought it would be easier to create a method that would do this. 