
cluttering our code with a slew of if statements. ViewPort comes with a fuzzy logic object called fuzzy.spin, which implements a complete fuzzy logic engine, and a control panel, which graphically displays the transfer functions and rule maps.

Now that we’ve understood enough about fuzzy logic for our application, we need to understand one more concept to build our balancing bot controller: the cascading PID loop. Basic PID (proportional-integral-derivative) controllers attempt to correct the error between a measured variable and a desired setpoint by calculating and then outputting a corrective action that adjusts the process to minimize the error. The PID controller has three parts that are summed to yield the output. The proportional part makes changes proportional to the error. The integral part eliminates the residual steady-state error in the system, but might lead to overshoots. And finally, the derivative part reduces the magnitude of overshoot and improves stability, but is sensitive to noise in the input signal.

In a cascading PID control, two PIDs are arranged with one PID controlling the set point of another. In our case, the outer loop controller will control the speed of the bot, while the inner loop controller, which reads the output of the outer loop controller as a setpoint, controls the speed of the motors driving the wheels. This type of control logic will let our bot achieve two goals: driving to a specified location and staying upright while only using one output, and driving the wheels a certain speed. See Fig. 6-10 for a diagram of the control logic.

The following Spin code implements the hybrid fuzzy logic cascading PID controller that keeps the bot balanced and allows us to steer and drive it like a car. It starts out by calculating the position error (posE) by subtracting the target position from the measured position. By minimizing this error with the top-level PID controller, we’ll keep the bot on the desired position. The posE is then fuzzified into five values stored in the A register of the fuzzy logic engine using the position error map. By defuzzifying this register with the velocity map, we get a target velocity (velT), which is proportional to

![](img/f49ac5502ff0e4268887508723e34748_268_0.png)

Figure 6-10 Diagram of DanceBot's control logic showing cascading PID controller.

the position error. We also defuzzify the A register using the tilt map. This yields an angle that's proportional to position error, which we'll use later as the derivative signal for the inner PID control. Calculating the velocity error (velE) from the measured velocity and target velocity (velT) is a straightforward difference. We fuzzify that result with the velocity map and defuzzify the result with the tilt map to get t2. Now we come to the top PID controller, where we use t1, t2, and tilt to calculate a target tilt for the inner PID controller. For the inner PID controller, we can calculate the proportional tilt error (tiltE), the integral tilt error (tiltI), and use the gyroscope (turn) signal as the derivative tilt error. Finally, we can calculate the output to drive the motor by summing the PID components of the inner controller.

```
posE:=-pos+posT 'posE=positive if on right of target
f.fuzzyf2(posE,f,posE) 'A=fuzzy posE
velE:=f.defuzzify2(f,velT) 'velE=positive if need to move right
tilE:=f.defuzzify2(f,tiltT) 'velE=positive if going slower than target
f.fuzzyf2(velE,f,velE) 'A=fuzzy velE
t2:=f.defuzzify2(f,tiltT)
'-t1:t2 is a pi controller, need d which is acceleration, use tilt
tilT:=t1-t2-tilt/6
f.share(@fuzz)
tilT:=tilt-tiltT 'tiltE=positive if tilted right of target
tilT:=tiltT/200 'tiltT=positive if tilted right for too long
tilI:=(tiltI<maxTI) #=maxTI
f.fuzzyf2(tiltE,f,tiltE) 'A=fuzzy tiltE
t1:=f.defuzzify2(f,motor)
f.fuzzyf2(turn,f,turn) 'A=fuzzy turn=positive if turning right
t2:=f.defuzzify2(f,motor)
motor:=-t1-t2/2 + tiltI/1500
```

## ACHIEVING BALANCE WITH VIEWPORT

Parallax built a great tool to load programs written in assembly or high-level Spin language to the Propeller. This is fine for getting started writing simple programs, but I quickly determined that I needed a more powerful debugging tool to develop and configure my robot. This led me to develop an application I now call ViewPort. I started by dedicating one of the eight cogs to continuously share data stored in the Propeller's memory with a PC application. This let me monitor and change variables, all while the other seven cogs were running at full speed. When I added a module that sampled all 32 I/O pins at 80 MHz, other hobbyists became interested in using my application to debug their integration code, and ViewPort was born. Since then I've added other capabilities to the ViewPort application to turn it into a complete debugging package.

In other parts of the book, you'll see how you can use ViewPort to debug Spin programs with its visual debugger, how to stream video to debug computer vision problems, and how to use the virtual instruments to measure signals. In this section, we'll use

### ViewPort Debugger

![](img/f49ac5502ff0e4268887508723e34748_270_0.png)

- Monitor/Change Variables
- Analyze Data
- OpenCV Vision Engine
- PhysX World Simulation
- Integrated Debugger

### Propeller with 8 Cogs

| Position | Encode pulse length/phase |
|---|---|
| QuickSample | Sample IO pins at up to 80 MHz |
| Kalman | 50 Hz update to eliminate drift |
| Fuzzy control | Measure tilt, balance, and keep position |
| PWM | Proportional fwd/rev |
| Conduit | Share data |
| Not used | Not used |

### DanceBot

![](img/f49ac5502ff0e4268887508723e34748_270_1.png)

- Gyro
- Accelerometer
- Encoder
- Camera
- Motors

Figure 6-11 System diagram with ViewPort, DanceBot, and six active cogs.

ViewPort to make sure all parts of our robot are working correctly before we put it all together to start balancing. First, refer to Fig. 6-11 to see how all the pieces fit together. The diagram shows ViewPort graphically showing the state of the system on a PC. It’s connected to the Propeller with a serial connection, where data can be sent to or from the bot. The Propeller is running code that we’ve discussed in this chapter on six of the eight available cogs. The “Motor” cog continually outputs direction and pulse width modulation data to the H-bridges to drive the motor, while the “Position” cog continuously runs code from the motor-spin object to track where the robot is by monitoring the quadrature encoder. The “Kalman” cog continually reads the accelerometer and fuses this measurement with the gyroscope reading with a Kalman filter to produce a clean and steady tilt measurement. Finally, the “Conduit” cog sends data to and from ViewPort, while the “Spin” cog executes the main fuzzy logic code to keep the robot balanced. Now that we understand the system, let’s take some measurements.

Let’s start by looking at the states of the Propeller’s I/O pins using ViewPort’s LSA view. Since the Propeller’s I/O pins are connected to sensors and actuators, looking at their state will tell us the raw signals that are sent to and from the Propeller. Refer to Fig. 6-12 to see 10 traces, which represent the communication with the accelerometer, gyroscope, motors, and encoders. The accelerometer clock (acCL) trace shows the pulses used to clock the data coming and going to the accelerometer over the accelerometer data (acDT) line using the FC protocol. Notice that multiple bytes are transmitted

![](img/f49ac5502ff0e4268887508723e34748_271_0.png)

Figure 6-12 ViewPort measurement of input/output signals.

to/from the accelerometer to first query and then read in the two bytes of the sensor. The gyro out (gyrOT) trace shows the pulse output to the gyroscope, which is returned slightly later in the gyro in (gyrIn) trace. As the bot is rotated, this signal gets both longer and shorter. The next four traces (m1p, m1r, m2p, m2r) are the direction and pulse width modulation lines used to control the two motors. And finally, the encoders (encA, encB) show the pulses received from the quadrature encoder; remember their frequency and phase tells us how quickly and in which direction the wheel is turning.

Refer to the Fig. 6-13 to see the sensors and the Kalman filter in action. The screenshot of ViewPort’s oscilloscope shows the values of three variables while I tilt the DanceBot back and forth. The blue trace shows the raw signal from the gyroscope—it’s a clean signal that indicates how quickly I’m rotating the bot—and the signal is highest when the bot is being turned. The red trace shows what happens when I integrate the signal
