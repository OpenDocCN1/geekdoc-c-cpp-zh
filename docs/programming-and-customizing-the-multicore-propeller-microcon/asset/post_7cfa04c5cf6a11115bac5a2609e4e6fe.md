
This page intentionally left blank

## DANCEBOT, A BALANCING ROBOT

Hanno Sander

### Introduction

The Propeller's multicog architecture allows you to tackle complex projects one step at a time. A project that's keeping me busy is my balancing robot that uses vision to interact with people. In the next two chapters, I'll describe how I built my robotic dance partner. In this first chapter, I'll cover the basics of building a balancing robot:

- The parts: Sensors, motors, and more
- The code: Which way is up?
- Achieving balance: How to avoid falling over
- Steering a balanced robot

**Resources:** Demo code and other resources for this chapter are available for free download from ftp.parallax-inc.com/PCMProp/Chapter_06.

### The Challenge

Balancing robots make a great platform for mobile robots. They are highly maneuverable, have great traction, and move more smoothly and naturally than other designs. Balancing robots are mechanically very simple. They only have two wheels with which they move through their environment. Each wheel is driven by its own motor, which makes the robots highly maneuverable. Since the robots maintain their own balance, they can be quite tall while maintaining a small footprint. They can turn on a dime, navigate precisely, and are a pleasure to watch while they keep their balance. See Fig. 6-1 for a picture of my DanceBot and this link for videos of the DanceBot in action: http://mydancebot.com/dancebot/videos.

![](img/f49ac5502ff0e4268887508723e34748_254_0.png)

Figure 6-1 DanceBot balancing on two wheels.

Building a robot that balances and maintains position robustly in any environment is not easy. Balancing robots are complex in that they require input from multiple sensors and must react quickly to changing conditions. A related problem typically taught in physics classes is the classic *inverted pendulum problem*. Unlike a normal pendulum, which hangs downward and is stable, the inverted pendulum has its mass above the pivot point and is, therefore, quite unstable. To keep the mass from falling, it must be actively balanced by moving the pivot point horizontally as part of a feedback system. For our balancing robot, we need a high-performance microcontroller to process the sensor input and calculations. The Propeller's multiple cogs allow you to split your complex project into simple parts that can be built and tested one at a time.

We're now blessed with wonderful hardware that makes it much easier and cheaper to build a balancing robot. In the past, the necessary sensors, motors, and processing power were more difficult to locate and expensive to buy. In particular, nanotechnology and parallel processing have opened the doors to today's balancing robots. Low-cost accelerometers using nano-scale cantilevers, and small, solid-state ceramic gyroscopes are readily available and easy to use. Being able to run multiple programs in their own processor while sharing a global memory makes it easier to build and test the software required for the robot.

The fun really starts when a balancing robot is combined with computer vision (see the next chapter). Computer vision allows the robot to see the world and interact with it. By tracking a target object, like a human, the balancing robot can literally dance with its partner; it becomes a “DanceBot!” By being tall and maneuverable, the DanceBot more closely resembles a dance partner than a four-wheeled car or stationary mechanism. It can face its partner by turning on its axis and moving forwards and backwards to maintain a desired distance. Interacting with a robot by dancing is more intuitive and pleasing than using remote controls or, even worse, programming it. Even young children can get in the action; see Fig. 6-2, in which my kids are interacting with my DanceBot.

Like people, balancing robots continually move to stay balanced; they don’t stand still. They continually move slightly forward and slightly back to keep from falling over and to maintain their desired position. They only stay still for the short time that their center of gravity is perfectly positioned over their wheels’ contact point on a level ground. This tendency to keep moving makes them great attention-getters. The human vision system is particularly sensitive to things that move. This helped our ancestors to survive by finding food and keeping us safe from predators. Now, advertisers use this trait to their advantage by using blinking lights and images that move or change over time. Builders of balancing robots can use it to their advantage, too, by drawing onlookers wherever they go!

![](img/f49ac5502ff0e4268887508723e34748_255_0.png)

Figure 6-2 Anja and Kyle with my DanceBot.

### Building the DanceBot

Okay, let’s build our DanceBot. What will we need? I’ve experimented with many designs and I’m happy with my setup (see Table 6-1). At some point, I’m planning to build a kit that will make it easier for others to build their own robots; if you’re interested, look at my web site. The following sections will describe each subsystem of the robot. I’ll start with an overview of the system and then get into the nitty-gritty details of which part I used, how to interface it, and how the Propeller will use it.

### MECHANICS—MAKE THE ROBOT MOVE

The mechanics of a balancing bot are simple: Two powered wheels control a rigid body. For the body, we could use everything from erector set parts (like VEX) to a small section of large-diameter transparent acrylic pipe (see Fig. 6-3 for inspiration). The pipe solution looks clean and lets you keep all the electronics inside while still letting people see what you’ve done. It’s also easy to drill holes for the motors.

For the motors, we’ll use the Lynxmotion Geared Motor (GHM-16). It runs on 12 VDC and has a 30:1 metal gear for an impressive stall torque of 4.6 kg-cm. At 12 V, with no load, it turns the axle at 200 RPM. This combination of high torque and good speed enables your robots to recover from hard pushes or uneven terrain. Lynxmotion also sells rubber wheels for this motor, so let’s use the 3.6 in diameter Dirt Hawg tires.

Before we dive into the details of the DanceBot, let’s look at an overview of how to allocate the Propeller chip’s 32 I/O pins to the various sensors and actuators (see Table 6-2). Luckily, the Propeller’s input and output pins are all general purpose. We can configure the behavior of each pin through software.

| PART | DESCRIPTION |
|---|---|
| Parallax Proto Board | Prototyping board with Propeller, power supply circuitry, and crystal |
| GWS PG-03 Gyro | Piezoelectric ceramic gyroscope |
| 2" GHM-16 Motors | Geared robot motor |
| LIS3L02DQ | Accelerometer |
| Acrylic tube | Frame for the DanceBot |
| 2 LMD18200 | H-bridge motor controller |
| 3.6 in diameter tires | Robot tires |
| Motor Encoder QME-01 | Quadrature encoder to sense position |
| 12 V Battery | Rechargeable battery to power motors and circuit |
| ViewPort | Debugging environment |

![](img/f49ac5502ff0e4268887508723e34748_257_0.png)

Figure 6-3 DanceBot mechanics showing frame, motors, and circuit board.

### TABLE 6-2 PROPELLER PINOUTS

| PROPELLER I/O PIN | PURPOSE |
|---|---|
| 3, 4, 26, 27 | Motor control: Drive 2 H-bridge chips with two pins to control the motor's direction and speed. |
| 12, 13 | Position: Read pulses from quadrature encoder to calculate position and speed of one motor. |
| 6, 7 | Accelerometer: Communicate with Accelerometer chip using I2C to measure acceleration. |
| 5, 8 | Gyroscope: Send and receive timed pulses to the gyroscope to measure the robot's change in tilt. |
| 30, 31 | Serial communication: Allow ViewPort, running on the PC, to monitor and configure the robot. |
| 28, 29 | EEPROM: Read the robot's program from the EEPROM. |
| 19, 23, 24 | Vision (see next chapter): Clock the ADC with a 10 MHz signal and read the digital representation of the camera's signal. |
