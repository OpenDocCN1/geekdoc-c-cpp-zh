the servo type. We just looked at the numbers and empirically determined these numbers for the SG90 servo. They are similar for most small servos:

```
p.start(7.5)
```

Now we move the servo through its entire range:

```
try:
  while True:
    p.ChangeDutyCycle(7.5) * turn towards 90 degree
    print("90 degrees")
    time.sleep(1) * sleep 1 second
    print('0 degrees')
    p.ChangeDutyCycle(2.5) * turn towards 0 degree
    time.sleep(1) * sleep 1 second
    print("180 degrees")
    p.ChangeDutyCycle(12.5) * turn towards 180 degree
    time.sleep(1) * sleep 1 second
```

Notice how we put the entire body of this program in try: except: clause? We did this so when your control-c out of the program, the program will shut down the servo motor and do some cleanup on the GPIO (release all pins back to the operating system). This is generally a good thing to do when you are dealing with GPIO pins directly.

```
except KeyboardInterrupt:
  p.stop()
  GPIO.cleanup()
```

Now it is time to run the program. Type the following into a terminal window:

```
sudo python3 servoTest.py
```

You should be rewarded by your screen printing out the following liens and your servo happily obeying your programmed orders. Change things out and try different angles and sequences. You can't hurt the servo by trying things.

```
90 degrees
0 degrees
180 degrees
90 degrees
0 degrees
180 degrees
90 degrees
0 degrees
```