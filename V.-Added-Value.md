Apart from referencing functions in the libraries that I used and basing my own PWM method off of previously existing code, I wrote all other aspects of my project from scratch. I created and implemented the following functions:
* `void displayCurrentTime(DateTime now)`
* `void incrementAlarmTime()`
* `void decrementAlarmTime()`
* `void turnOnLED(DateTime now)`

I wrote the logic for the alarm clock.
* `if((alarmHour == now.hour()) && ((alarmMinute-now.minute()) == 15))`
* `else if(((alarmHour-now.hour()) == 1) && ((now.minute()-alarmMinute) == 45))`