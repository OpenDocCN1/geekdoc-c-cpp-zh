# But Wait, There Is More ...

Because we have all this hardware set up, how about we do one more interesting project? Let’s make this a variable brightness LED by using PWM (pulse width modulation) to vary the brightness of the LED.

Pulse-width modulation (PWM) is a technique by which you vary the amount of time a signal is at a 1 versus the amount of time the signal is at a 0. Because our LED turns on when it is at a 1 and turns off at a 0, if we vary the time it is at a 1 versus a 0 then we can control the brightness to the human eye. This ratio is called the duty cycle. (See Figure 1-11.) 100 percent duty cycle means it is on 100 percent of the time, whereas a duty cycle of 0 percent means it is off all the time. Varying the time the signal is on will change the brightness of the LED.

![](bbox=[0.2, 0.35, 0.9, 0.65])

Enter this Python code into nano and save it as HelloWorld2.py:

```
from gpiozero import PWMLED
from time import sleep
led = PWMLED(12)
while True:
    led.value = 0 * off
    sleep(1)
    led.value = 0.5 * half brightness
```