The formula used is Distance = Echo signal high time * Sound speed (340M/S)/2.

In the following code, the call to `ultra_checkdist()` calls the software that sets the transmit GPIO bit and then waits for the returning echo, marking the time received. It then calculates the time of transit and reports the distance in meters, which we convert to centimeters:

```
print ()
print ("___________________")
print ("Ultrasonic Distance Test")
print ("___________________")
average_dist = 0.0
for in range(0,10):
    distance = ultra_checkdist()
    average_dist = average_dist + distance
    print ("Distance = {:.6f}cm".format(distance*100))
time.sleep(1.0)
average_distance = average_distance / 10
print ("average_dist={:.6f}cm".format(average_dist*100))
```

# Assembling the Robot

The PiCar-B comes with an assembly manual complete with pictures of how things go together. (See Figure 2–9.)

It took us about four hours to put together the robot and get to the point to begin testing.

Do not go beyond Chapter 2 in the PiCar-B assembly manual. Chapter 3 starts installing all the Adeept software on the Raspberry Pi, and you will want to test the robot using the software in this book to better understand the parts of the robot before continuing.

So, first read the following helpful tips and then go build your robot; meet us back here to start testing it. Calibrating your servos is the first step in testing! Then we run a full system test. Figure 2–10 shows the assembled robot.