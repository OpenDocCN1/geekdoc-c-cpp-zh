
![](img/f49ac5502ff0e4268887508723e34748_272_0.png)

Figure 6-13 ViewPort measurement of the tilt system.

from the gyroscope: here, the signal is highest when the bot is turned all the way to one extreme. At first, the red trace accurately reflects the bot's tilt. However, over time, the integration errors add up and the signal has drifted so far as to be useless. The green trace shows the raw signal from the accelerometer—notice how noisy it is because it's continually registering small accelerations. However, averaged over time, it accurately indicates which way the bot is tilted. The purple trace is the output of the Kalman fused signal. It's clean and doesn't drift over time, perfect for controlling our robot.

Ensuring that both of these figures are correct helps us confirm that the robot is working correctly. With something this complex, it's almost impossible to track down the source of a problem to a loose wire if we don't have a tool that shows us what's going on! Now that our robot is wired correctly and we've confirmed that our sensors and calculations are correct, let's see the robot balance.

## Controlling the DanceBot

The DanceBot is controlled like a car: It requires two channels of information. Channel 1, speed, controls how fast the bot should travel. Channel 2, turn rate, controls how quickly the bot should turn about its own axis. DanceBot manages its two motors to stay balanced and to achieve the desired input. Unlike a car, the bot is capable of turning in place. At first, I controlled my robot with remote control to get the hang of it. It took me much longer to get it to drive programmatically to where I wanted. Here's some code that continually drives the robot in a figure 8 by driving at a set speed while turning in one direction and then the other.

```
repeat
  repeat 200
    bal.do(10, 10, 0)
  repeat 200
    bal.do(10, -10, 0)
```

I quickly realized that while programming the DanceBot to move by itself was fun, it would be much more fun if it could interact with others as well just by watching what they were doing. Read the next chapter to find out how I added computer vision to my DanceBot.

## Summary

Although the DanceBot is quite complex, the Propeller's multicog architecture makes it easy to understand, build, and debug each of the bot's subsystems one at a time. In this chapter, we've integrated powerful sensors to the Propeller to measure the robot's position and orientation in the world. Coupled with our control logic, we were able to build a robot that balanced itself while we steered it like a normal RC car. In the next chapter, we'll add computer vision capabilities to the robot to make it interactive.

## Exercises

In this section, we are going to explore a number of exercises with the Propeller-powered balancing robot.

- 1. Try changing the center of gravity of the robot. What happens when the center of gravity is made higher, for example, by attaching a heavy weight to the top of the bot? Does this make balancing easier or harder?
- 2. Try using different wheels on different surfaces. What happens when the robot's contact area with the ground gets smaller or larger?
- 3. Try running the robot up and down inclined surfaces. Does the robot stay balanced? Why?

This page intentionally left blank

## CONTROLLING A ROBOT WITH COMPUTER VISION

Hanno Sander

## Introduction

The Propeller is powerful enough to capture and analyze video. In this chapter, I’ll look at two vision technologies that can control a robot with computer vision. Here’s what we are going to cover in this chapter:

- ■ Computer vision: Seeing and understanding the world one pixel at a time
- ■ Using computer vision in our robot to interact with people
- ■ Developing a vision engine that runs on the Propeller: PropCV
- ■ Integrating with OpenCV for state-of-the-art computer vision

**Resources:** Demo code and other resources for this chapter are available for free download from ftp.propeller-chip.com/POMProp/Chapter_07.

## VISION-GUIDED ROBOTS

It’s time to build more sophisticated robots. With today’s technology, our robots should no longer require us to program their every move or steer them via remote control. Instead of stumbling through the world with touch and proximity sensors, our robots should stand up and watch where they’re going. The future of vision-guided robots is bright. Let’s see how we’ll get there.

The Propeller provides a great entry into vision-guided robots. It’s powerful enough to process video and has enough memory to perform simple vision algorithms. But most importantly, it’s easy to integrate with all sorts of robotic sensors and actuators. The Parallax community has written Propeller objects for almost anything you would want to interface with. Integration is typically as simple as downloading an object and running the code in one of the Propeller’s eight cogs. Once you’ve configured your robot, adding vision capabilities is a matter of choosing how much sophistication you require. ViewPort’s PropCV vision engine provides simple vision capabilities and runs on as little as one of the Propeller’s cogs. Yet, the OpenCV vision engine integrated into ViewPort gives you access to state-of-the-art computer vision—recently used to win the Defense Advanced Research Projects Agency (DARPA) competition by guiding a car autonomously through an urban setting.

## Understanding Computer Vision

A touch sensor is easy to understand. When something touches the sensor, the switch closes and the robot can react to that event. A vision sensor is a bit more complex. First, the robot’s camera, or set of cameras, needs to image the environment by focusing and registering the incoming light and turning it into a video signal. The video signal is digitized and stored in the processor’s memory. Vision filters are applied in a vision chain to analyze the scene. At the end of the vision chain, the large amount of incoming video data has been processed into the nugget that tells the robot what it needs to know. See Fig. 7-1 for a diagram. For example, the robot can sense the location of a guide pattern, the presence of an obstacle, or even the location of a beer bottle. Once the location or presence of the desired object has been calculated, the robot can react appropriately—for example, drive to the beer bottle and pick it up with its gripper. Central to this whole process is the design of the vision filters.

Users familiar with photo-editing software like Adobe Photoshop have plenty of experience with filters. In Photoshop, I can apply the “brighten” filter to make my image brighter. So how does the program accomplish this behind the scenes? The picture is

![](img/f49ac5502ff0e4268887508723e34748_276_0.png)

Figure 7-1 In a vision sensor, video is filtered to yield a nugget, which controls the robot.

made up of many individual pixels, thousands in each row with thousands of rows. Each pixel has a color that’s specified by some number of bytes. For example, a 24-bit color image might use one byte to specify how red the pixel is, one byte to specify how blue, and one byte to specify how green for a total of three bytes. When the “brighten” filter is applied, the individual bits in each byte of every pixel are manipulated to make the image brighter—for example, by adding a value to each byte.

In computer vision, filters have to be applied continually, ideally as fast as new images come from the robot’s camera. This can require significant computer processing power and memory to manipulate all the bytes that make up each image. Also, while it’s easy to code a filter that will brighten an image, designing a filter that will find a bottle of beer in a cluttered room is much more difficult.

Decades of research have been spent trying to understand how the human brain processes vision. We’ve learned that the brain’s vision system has many parts, each of which is specialized for some task. For example, some cells in our eyes are active only when we’re looking at lines at a certain angle, and further along the chain, neurons are arranged to decode three-dimensional information from our two eyes. Some researchers have even found a neuron that recognizes just the subject’s grandma! Almost half of the human brain is dedicated to processing vision. It takes that much computing power to do what we take for granted. Luckily, modern desktop computers and even the Propeller are getting to the point that we can apply them to computer vision.

## PropCV: A Computer Vision System for the Propeller

In the next sections we’ll build a complete computer vision system that will run entirely inside the Propeller. I originally built PropCV so that my kids could dance with my DanceBot, but it’s now a part of ViewPort, so people can use it for all sorts of projects. One of our customers is even working on a project to make industrial robots weld more accurately. So, what’s involved? We’ll start by building a frame grabber to digitize video from a camera for storage in the Propeller’s main memory. Then, we will continue by building different filters to process the video and recognize different objects.

## FRAME GRABBER

I designed PropCV to work for any video source that can output a National Television System(s) Committee (NTSC) composite signal, which makes the solution highly flexible. I used a $20 grayscale camera that fits on my fingertip, while others use professional-quality camcorders with autofocus and a servo-driven zoom lens. I have chosen the C-Cam-2A camera for the DanceBot. It measures just 16 × 16 × 16 mm, uses less than 100 mW at 5 V, and only has one option: the gamma setting. (See Fig. 7-2 for the complete vision hardware for my robot.) The output signal consists of a 1 V peak-to-peak composite video signal when terminated into 75 ohms. Like other NTSC composite
