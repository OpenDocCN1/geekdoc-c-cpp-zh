
if X < 310:
    mu1 = int((320-X)/3)
    # scale mu1 to 50 (50 is the middle)
    mu1 = int((mu1/320.0)*50.0)
    hoz_mid_orig=mu1
    if hoz_mid_orig < look_left_max:
        pass
    else:
        hoz_mid_orig = look_left_max
    print("mu1 = ", mu1)
    print("hoz_mid_orig=", hoz_mid_orig)
    RI.headTurnPercent(hoz_mid_orig)

The preceding section of code checks to see whether the radius of the ball is greater than 10 pixels on the screen. If so, it moves the head partially toward the ball. You know the X coordinate of the ball from the OpenCV function cv2.minEnclosingCircle() and the cv2.moments() function. The center of the mask image is called the moment of the image. Moment is borrowed from those pesky mechanical engineers and in a sense represents the center of gravity of the mask image. (If the image were a perfect circle, the moment would be in the middle of the circle.)

## Looking around for the ball

The last section of code that you will examine pertains to what happens if the robot has not spotted anything that looks like your blue ball target. You want to do a little searching to find whether that blue ball is lurking somewhere you can't see. The simple algorithm we are using works well enough for our example (although we could do a much better job of searching):

```
# this is the scan for target section of code
print("scanning for target")
RI.stopMotor()
#motor.motorStop()
# we have nothing so start scanning
RI.HeadTurnPercent(random.randint(0,100))
RI.headTiltPercent(50)
RI.WheelsPercent(100)
# move back periodically to look around
if (random.randint(0,5) == 1):
    RI.motorBackward(motor_speed,scan_motor_duration)
```

If you don't have a blue ball target, the head randomly scans by moving the robot head and, every three scans, backs up and chooses a different field of view. It's interesting to watch the robot in action and try to figure out better search strategies to implement in the code. Make your robot smarter!

## The Main Program

The main part of the FindAndChaseTheBall.py program initializes the camera, starts the threads, and sets up the configuration variables, which are described shortly. It also brings the robot to a known state by zeroing all the servos and wheels.

### The program's configuration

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

First you set the distance parameters. The distance_stay variable is set to 20cm with a +/- 2cm error in the distance_range variable. The error bound of 2cm is important because your robot drive isn't very accurate and will overshoot or undershoot the 20cm stay distance.

hoz_mid_orig and vtr_mid_orig set the middle value (50%) for the servo motors, all given in percent because you are using the percent driver servo functions from the RobotInterface library.

The motor_speed and motor_duration numbers will change depending on the surface and the battery strength. These numbers are for normal, not flush, carpets. If you're using the robot on a noncarpeted area, use lower values for the motor durations.

## Setting the ball's color

To tell OpenCV the color of the ball, you use the HSV (hue, saturation, value) colorspace. (Another way of looking at colors is using RGB.) You set two values: colorLower and colorUpper. These reflect a color band around the ball color (think blue or a little less blue):

```
colorLower = (65, 66, 97)    #The HSVcolor that openCV will look for
colorUpper = (131, 225, 255) #bounds for the openCV search
```

Setting these HSV values correctly requires some experimentation to get right and depends on the color of your ball and the local lighting conditions. Lighting conditions are the bane of every robot machine-vision project; making your lighting consistent and sufficiently bright is difficult. People adapt to differing lighting conditions easily, but robots don't.

To set your ball color correctly, place your ball in front of the robot and start the following program, which is included in the Robot directory in the software download:

```
sudo python3 testColor.py
```

The screen shown in Figure 4-10 appears. Note the mask screen to the left, the video frame from the Pi camera in the middle, and then the mask applied to the Pi camera video frame on the right.

Adjust the upper two slide bars (representing the lower bound of the color) until you object appears and then adjust the upper bound to 131,255,255. Experiment until you get a nice round mask. Don't be surprised if you have to come to do this process again after you see your robot in your lighting environment.

Time to do some ball chasing.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_663_0.png)

FIGURE 4-10: Screen for the blue ball color configuration.

## Chasing the ball

Put the ball about 1 meter in front of the robot, as shown in Figure 4-11. Then start the ball chase program by typing the following in a Terminal pane:

```
sudo python3 FindAndChaseTheBall.py
```

The robot starts looking around and tries to find the ball. After a few seconds, you’ll see two windows on your Pi screen. One window shows you the Pi camera video frame, and the other shows you the OpenCV mask generated to find your ball.

You will be amazed at how sophisticated the program seems — until it starts doing stupid things. We will continue to tweak this program and will post updates on the Python All-in-One Archives at https://github.com/switchdoclabs/Python-All-In-One-3rd-Edition/tree/main.

To see a video of one of our tests, go to https://youtu.be/CopeiI-qT6U.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_664_0.png)

FIGURE 4-11: Raspberry Pi trying to chase the ball.

## Program notes

Here are few program notes that we want to pass along:

> A blue ball may not be the best choice for a ball in every environment. Our robot was picking up the blue ball, but it also headed to a window with a blue tint of light through the curtains, the door to the SwitchDoc Labs laboratory (which has a grow light for the Raspberry Pi SmartGardenSystem, with just enough blue light reflected off the door, and even the overhead light. Not the smartest robot dog in the world. Depending on your environment, a bright green or yellow ball might be best. We suspect yellow would have done well in our test environment.

> The scanning algorithm for finding the ball is rudimentary. A much better ball search algorithm would detect when the robot runs into something and can no longer move forward.

> A method for determining when the robot has fixated on something that is not a ball (such as the window) would be helpful. Figure 4-12 illustrates the problem. You could generate a better image by doing more geometry analysis and size/shape filtering to reject nonball-like things.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_665_0.png)

FIGURE 4-12: Missing balls for other targets.

## OTHER TASKS FOR THE ROBOT

As part of a more sophisticated Python brain on the PiCar-B, you can do a number of things with neural networks and other AI techniques. Here are a few examples:

- **Focus only on cats:** Retrain the Cats and Dogs network to focus only on cats, lumping everything else into a “not cat” category. You can use the neural network you trained earlier in this chapter because the Cat and Dog training image set tends to classify anything that doesn’t look like a cat as a dog.

- **Check if Santa is here:** Grab a frame once in a while from the streaming video from the Raspberry Pi and check with a neural network trained on Santa images to determine whether Santa is here for Christmas. Impossible! No, wait. It’s been done in a cool series of articles at https://www.pyimagesearch.com/2017/12/18/keras-as-deep-learning-raspberry-pi/.

- **Use Alexa to control your robot:** Use the power of the Amazon Alexa program to order your robot around. If you’d like to see how to connect your Raspberry Pi to Alexa to do this type of project, check out the e-book Voice Time: Connecting Your Raspberry Pi to the Amazon Alexa by John Shovic.
