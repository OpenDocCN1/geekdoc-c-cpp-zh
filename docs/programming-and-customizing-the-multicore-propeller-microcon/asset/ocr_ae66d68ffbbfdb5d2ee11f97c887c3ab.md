# # Controlling the DanceBot

The DanceBot is controlled like a car: It requires two channels of information. Channel 1, speed, controls how fast the bot should travel. Channel 2, turn rate, controls how quickly the bot should turn about its own axis. DanceBot manages its two motors to stay balanced and to achieve the desired input. Unlike a car, the bot is capable of turning in place. At first, I controlled my robot with remote control to get the hang of it. It took me much longer to get it to drive programmatically to where I wanted. Here's some code that continually drives the robot in a figure 8 by driving at a set speed while turning in one direction and then the other.

```
repeat
  repeat 200
    bal.do(10, 10, 0)
  repeat 200
    bal.do(10, -10, 0)
```

I quickly realized that while programming the DanceBot to move by itself was fun, it would be much more fun if it could interact with others as well just by watching what they were doing. Read the next chapter to find out how I added computer vision to my DanceBot.

# ## Summary

Although the DanceBot is quite complex, the Propeller's multicog architecture makes it easy to understand, build, and debug each of the bot's subsystems one at a time. In this chapter, we've integrated powerful sensors to the Propeller to measure the robot's position and orientation in the world. Coupled with our control logic, we were able to build a robot that balanced itself while we steered it like a normal RC car. In the next chapter, we'll add computer vision capabilities to the robot to make it interactive.

# ## Exercises

In this section, we are going to explore a number of exercises with the Propeller-powered balancing robot.

+   1. Try changing the center of gravity of the robot. What happens when the center of gravity is made higher, for example, by attaching a heavy weight to the top of the bot? Does this make balancing easier or harder?
+   2. Try using different wheels on different surfaces. What happens when the robot's contact area with the ground gets smaller or larger?
+   3. Try running the robot up and down inclined surfaces. Does the robot stay balanced? Why?