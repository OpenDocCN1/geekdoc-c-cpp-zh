```
botFrontLED.on("GREEN")
moveCount = 0
if (DEBUG):
    print(".distance close enough ={:6.2f}cm"
          .format(current_distance))

time.sleep(5.0)
# back up and do it again
RI.motorBackward(100,1.0)
else:
    if (DEBUG):
        print(".moving forward ={:6.2f}cm"
              .format(current_distance))
    # Short step forward
    bothFrontLEDson("RED")
    RI.motorForward(96,0.56)
    moveCount = moveCount + 1

# Now check for stopping our program
time.sleep(1.0)
if (moveCount > REPEAT_MOVE):
    Quit = True

except KeyboardInterrupt:
    print("program interrupted")

print ("program finished")
```

This is a great example of the use of feedback in robotics. The robot first checks to see if it is less than one meter (1000cm) from the wall. If it is, it slowly starts to advance towards the wall in short little steps. When it is closer than 10cm to the wall, it stops, then waits five seconds and backs up to do it again.

It also gives up if it takes more than 10 moves to get to the wall, if somehow we have moved further than 1000cm away from the wall, or if the user has hit Ctrl-C to interrupt the program.

Note how we use the LEDs to give feedback to surrounding people as to what the robot is doing. This sort of visual feedback is an important part of making human-robot interaction more efficient, understandable, and safer.

The main structure of the program is contained within a Python while loop. As long as we haven't interrupted the program (or one of the other quit criteria hasn't been satisfied) our little robot will keep working until the battery goes dead.