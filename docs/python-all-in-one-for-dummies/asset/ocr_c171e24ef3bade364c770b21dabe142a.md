# # The Main Program

The main part of the FindAndChaseTheBall.py program initializes the camera, starts the threads, and sets up the configuration variables, which are described shortly. It also brings the robot to a known state by zeroing all the servos and wheels.

# ## The program's configuration

The following section of the main program sets the constants defining the behavior of the robot:

```
########################################
# configuration variables
########################################

distance_stay = 20   stay away from target (cm)
distance_range = 2   accept this error in distance_stay (cm)
dis_data = 0 # current ultrasonic range (cm)

# head turn (hoz) and tilt middles (vtr) - in percent
vtr_mid = 50
hoz_mid = 50

# where they start (head turn and tilt)
hoz_mid_orig = 50
vtr_mid_orig = 50

# sets the max and minimum numbers (in percent) for head tilt and head turn
look_up_max = 100
look_down_max = 0
look_right_max = 0
look_left_max = 100

# motor speed variables - these may have to be tweaked depending
# on the kind of floor on which you are operating your robot.
motor_speed = 100
motor_duration = 0.40 # normal approach target duration
turn_motor_duration = 0.50 # during turn duration (needs to be a little longer)
scan_motor_duration = 0.50 # how long to back up during scan
# for target operations
```

First you set the distance parameters. The distance_stay variable is set to 20cm with a +/- 2cm error in the distance_range variable. The error bound of 2cm