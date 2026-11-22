
- 5. In line 23, the input velocity error e[], error rate de and integral error ie, as well as PID parameters, Kp, Ki, and Kd, are declared and defined.

- 6. The system clock is defined in line 24. The GPIO Ports B, D, and F are clocked and enabled in line 25.

- 7. The codes in lines 26~31 are used to configure the related GPIO pins to be digital output or input pins to enable them to work as PHA and PHB or LED-driven pins.

- 8. In lines 32 and 33, both user-defined functions, InitPWM() and InitQEI(), are called to initialize and configure the PWM1 and QEI0 modules to make them ready to output desired PWM values and receive rotary encoder feedback speed values to perform the closed-loop control function.

- 9. An infinite while() loop is started at line 34 to enable the program to repeatedly output the desired PWM value to drive the motor to rotate in a constant speed.

- 10. The codes in lines 36 and 37 are used to enable the PWM1_2B PWM output pin and the PWM1 module.

- 11. A selected desired PWM value, which is 25%, is assigned to the s variable that is to be sent to the DC motor to make the motor rotate in line 38. This PWM value 1000 can be considered to be a desired velocity input setup value, 450 PPR, for the target motor rotating velocity since ES = K × PWM = 0.45 × PWM = 0.45 × 1000 = 450.

- 12. The desired PWM value 1000 or the target motor velocity 450 PPR stored in the variable s is sent to the motor to make the motor rotate in line 39, and this setup motor velocity is sent to the first velocity error e[1] to be reserved in line 40.

- 13. Starting at line 41, a for loop is used to repeatedly send out this desired motor setup velocity value 225 PPR that is equivalent to PWM = 500; get the feedback encoder velocity value es in line 43, and then compare both values to calculate the velocity error e[0] in line 44, error rate de in line 45, and integral error ie in line 46.

- 14. In line 44, in order to get the velocity error, the feedback encoder velocity is converted to the corresponding PWM value by multiplying HS = 1/0.45 = 2.22 since es = 0.45 × PWM, and PWM = es/0.45 = es × 2.22. The simulated PID control gains Kp, Ki, and Kd are used to estimate the optimal PWM output value in line 47.

- 15. In line 48, the current velocity error e[0] is sent to the next error e[1] to be reserved.

- 16. The calculated optimal PID control output is sent to the motor to try to rotate the motor in a constant setup speed in line 49. Then the system is delayed by some time to make the motor rotating speed stable in line 50.

- 17. The codes in lines 51 and 52 are used to collect the first 100 motor encoder feedback velocity values and save them into a data array motor[100]. These velocity values can be used to analyze the actual motor step response later with the MATLAB® plot() function.

- 18. The codes in lines 54 and 56 are used to enable a Low level applied on the motor driver to stop the DC motor and disable the PWM1 module.

- 19. Another for loop is used to make this Low output with a certain period of time in lines 57 and 58.

The second part codes for this project contain the codes for the InitPWM() and InitQEI() functions. For the detailed codes about these two functions, refer to the project CalibEncoder built in Section 10.3.9.1 since both of them are identical with those functions defined in this project.

```
% plot the PID closed-loop motor step response - 100 samples
t = 1:100;
Y = [0, 0, 0; 0, 5, 49, 49, 49, 179, 179, 179, 179, 287, 297, 297, 297, 326, 326, 326, 364, 364, 364, 364;
    364, 364, 388, 388, 405, 405, 405, 416, 418, 418, 418, 426, 426, 426, 426, 432, 432, 432, 432, 435, 435;
    435, 440, 440, 440, 440, 441, 441, 443, 443, 443, 443, 443, 443, 443, 443, 444, 444, 444, 444, 444, 444;
    444, 444, 445, 445, 445, 445, 446, 446, 446, 450, 450, 450, 450, 450, 499, 499, 499, 499, 499, 499, 499;
    499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499, 499];
plot(t, Y);
grid
xlabel('Number of Samples');
ylabel('Motor Output Speed (PPR)');
title('PID Closed-Loop Motor Step Response');
```

Figure 10.50. The codes to plot the motor step response.

Also refer to Section 10.3.9.1 to set up the environments for this project; build and run the project if everything is fine. As the project runs, one can find that the motor is rotating periodically from Low to High and from High to Low.

To confirm the performance of the PID controller applied on this closed-loop motor control system, one can use the 100 collected encoder velocity values stored in the motor[] data array. One needs to record and convert them from hexadecimal to the decimal values, and then create a MATLAB® script and put these data into a data array or a vector to plot them in the time domain to check its performance.

A piece of example codes is shown in Figure 10.50 and it is saved as a MATLAB® Script file named PlotMotorPIDStep.m. When running this MATLAB® script file, the step response of this PID closed-loop motor control system is plotted in the time domain, as shown in Figure 10.51.

Next let’s take care of the fuzzy logic controller to improve the control performance to this closed-loop motor control system.

![](img/29c1e26d256d271a32813b5132218e81_919_0.png)

Figure 10.51. The step response of the actual closed-loop motor control system. (Reprinted with the permission of MathWorks, Inc.)

## 10.5 THE FUZZY LOGIC CLOSED-LOOP CONTROL SYSTEM

The fuzzy logic controller belongs to a general-purpose controller that can handle both linear and nonlinear control systems. As we know, the PID controller can only handle the linear system or a linear time-invariant (LTI) system. However, all actual systems in our world are nonlinear systems. In order to develop a closely matched controller to control nonlinear systems, the fuzzy logic controller is a good candidate.

The procedure of developing a fuzzy logic controller is as follows:

- 1. Fuzzification process: Convert crisp variables to the fuzzy variables.
- 2. Control rule process: Design control rules.
- 3. Defuzzification process: Convert fuzzy variables back to crisp variables.

Figure 10.52 shows this fuzzy logic controller developing process. To build a fuzzy logic controller (FLC), both input error e and error rate Δe need to be calculated in advance and both work as inputs to the FLC.

### 10.5.1 The Fuzzification Process

The so-called fuzzification process is to convert the crisp variables to the corresponding fuzzy variables. The converted fuzzy variables are presented by a group of membership functions. Before doing this conversion, the range of the inputs (input error and error rate) and the output of the system should be determined first. In this way, the membership functions for the input error, the error rate, and the output of the system can be defined, respectively.

For the present application, the ranges of the input and the output of the system are given in Table 10.22.

These input velocity errors, error rates, and output motor speeds are calculated based on the data collected from the CalibEncoder and the PID-Control projects. For example, the minimum input velocity error is 49 – 450 = –401. The maximum input velocity error rate is 179 – 49 = 130, and the range of the motor PWM output values are –2000~2000 (50%). A symmetry data structure is used. Although the –2000 motor PWM value can never exist, for the fuzzy system design purpose a symmetry structure is recommended to be considered and applied for the fuzzy controller.

![](img/29c1e26d256d271a32813b5132218e81_920_0.png)

Figure 10.52. The developing procedure of the fuzzy logic controller.

Table 10.22. The range of the input error, error rate and the output.

| Variable | Range of the Variable | Units |
|---|---|---|
| Input Error e | -400 ~ 400 | PPR |
| Input Error Rate de | -1300 ~ 1300 | PPR |
| Motor PWM Value | -2000 ~ 2000 | PWM |

To represent these input and output variables using fuzzy sets, a set of linguistic variables are chosen to represent a 5-degree of error, 5-degree of error rate, and 5-degree of control output. Membership functions are constructed to represent the input and output in which degree belongs to a different membership set or linguistic variable set.

The linguistic variables are defined as follows:
- Inputs: LN, Large Negative; LP, Large Positive; SN, Small Negative; SP, Small Positive; ZE, Zero
- Output: LN, Large Negative; LP, Large Positive; SN, Small Negative; SP, Small Positive; ZE, Zero

The membership functions of the input error, the error rate and the controller output are shown in Figure 10.53. The units for all of these variables are PPR and PWM value.

The MATLAB® Fuzzy Logic Toolbox™ is used to build and develop this fuzzy controller. Both inputs, error and error rate, used the Gauss waveform as the shape of the membership functions (MFs). But the output PWM values used the triangular form as the shape of its MF.

![](img/29c1e26d256d271a32813b5132218e81_921_0.png)

Figure 10.53. Membership functions for input error, error rate, and output.
