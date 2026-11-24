```
# Close to 10cm with short moves
DISTANCE_TO_MOVE_TO = 10.0
# How many times before the robot gives up
REPEAT_MOVE = 10

def bothFrontLEDsOn(color):
    RI.allLEDSoff()
    if (color == "RED"):
        RI.set_Front_LED_On(RI.right_R)
        RI.set_Front_LED_On(RI.left_R)
        return
    if (color == "GREEN"):
        RI.set_Front_LED_On(RI.right_G)
        RI.set_Front_LED_On(RI.left_G)
        return
    if (color == "BLUE"):
        RI.set_Front_LED_On(RI.right_B)
        RI.set_Front_LED_On(RI.left_B)
        return

try:
    Quit = False
    moveCount = 0
    bothFrontLEDsOn("BLUE")
    while (Quit == False):
        current_distance = RI.fetchUltraDistance()
        if (current_distance >= DISTANCE_TO_IGNORE):
            bothFrontLEDsOn("BLUE")
            if (DEBUG):
                print("distance too far = {:.2f}cm"
                    .format(current_distance))
        elif (current_distance <= 10.0):
            # reset moveCount
            # The robot is close enough
            bothFrontLEDsOn("GREEN")
            moveCount = 0
            if (DEBUG):
                print("distance close enough = {:.2f}cm"
                    .format(current_distance))
                time.sleep(5.0)
            # back up and do it again
            RI.motorBackward(100,1.0)
    else:
        if (DEBUG):
            print("moving forward = {:.2f}cm"
                .format(current_distance))
            # Shot step forward
```