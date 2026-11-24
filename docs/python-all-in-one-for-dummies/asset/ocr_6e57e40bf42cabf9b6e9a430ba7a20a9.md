+   5. Figure out how to move toward the ball.
+   6. Move to the ball until it is 20cm (+/- 2cm) away.
+   7. Report what is going on to the screen.
+   8. Stay near the ball.

We have a main program (basically Step 1), which does very little. The work of the program happens in three threads: the ultrasonic thread; the video display thread; and the OpenCV frame analyzer thread. We discuss each one of these threads next.

# The ultrasonic thread

The ultrasonic thread, dis_scan_thread(), is by far the simplest thread of the program:

```
def dis_scan_thread():     #Get Ultrasonic scan distance
    global dis_data, dis_scan
    while 1:
        while dis_scan:
            dis_data = RI.fetchUltraDistance()
            uprint("dis_data:", dis_data)
            time.sleep(0.2)
        time.sleep(0.2)
```

Note that this thread never ends. That isn't a requirement of a thread (some worker threads finish their job and then quit), but it is typical of a thread to never complete.

The thread uses the RobotInterface library (RI) to read one sample from the ultrasonic sensor on the front of the robot. See the two global variables at the top? The dis_data variable is the current distance, and dis_scan allows other programs to turn scanning on and off.

The time.sleep(0.2) line tells the operating system to pause this thread for 200msec and go ahead with other tasks. Without the sleep statement, the thread would consume the entire single CPU core. (The Raspberry Pi 4B has four total CPU cores) and waste a bunch of processing power (and electrical power) getting samples faster than required by our program. Our robot does not move very far in 200msec, so getting distance samples faster than 200msec doesn't make sense in our robot application.