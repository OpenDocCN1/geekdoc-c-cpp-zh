```
print("Turn Count =", turnCount)

# check for stuck car
if (checkForStuckCar(current_distance,
    previousDistance, previous2distance)):
    # we are stuck. Try back up and try Random turn
    bothFrontLEDSOn("RED")
    if (DEBUG):
        print("Stuck - Recovering =({:.2f}cm"
        .format(current_distance))
    RI.wheelsMiddle()
    RI.motorBackward(100,1.00)

# now determine which way to turn
# turn = 0 turn left
# turn = 1 turn right
turn = randint(0,1)

if (turn == 0): # turn left
    # we turn the wheels right since
    # we are backing up
    RI.wheelsRight()
else:
    # turn right
    # we turn the wheels left since
    # we are backing up
    RI.wheelsLeft()
    time.sleep(0.5)
    RI.motorBackward(100,2.00)
    time.sleep(0.5)
    RI.wheelsMiddle()

# load state for distances
previous2distance = previousDistance
previousDistance = currentDistance

# Now check for stopping our program
time.sleep(0.1)
if (turnCount > REPEAT_TURN+1):
    bothFrontLEDSOn("RED")
    if (DEBUG):
        print("too many turns in a row")
    Quit = True

except KeyboardInterrupt:
    print("program interrupted")

print ("program finished")
```