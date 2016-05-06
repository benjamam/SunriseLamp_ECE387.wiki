I created and implemented the following functions:
* `void displayCurrentTime(DateTime now)`
* `void incrementAlarmTime()`
* `void decrementAlarmTime()`
* `void turnOnLED(DateTime now)`

I wrote the logic for the alarm clock.
* `if((alarmHour == now.hour()) && ((alarmMinute-now.minute()) == 15))`
* `else if(((alarmHour-now.hour()) == 1) && ((now.minute()-alarmMinute) == 45))`

I created my own PWM delay array `int delays[64]` and modified `int sunrisespeed` in order to provide the exact specifications I wanted for my LED.

I created a header filed called `AlarmClock.h` that contains definitions for pins that I used for the push buttons and LED as well as constants.