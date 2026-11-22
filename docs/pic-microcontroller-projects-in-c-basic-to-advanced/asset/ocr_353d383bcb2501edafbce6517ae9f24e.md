```
STEP = 1;
// Send STEP pulses
STEP = 0;
Delay_Ms(1);
}
Delay_Ms(5000); // Wait 5 s
// Now rotate anticlockwise 10 revolutions
// DIR = 1;
for(i = 0; i < 2000; i++)
{
STEP = 1; // Send STEP pulses
STEP = 0;
Delay_Ms(1);
}
// End. Wait here forever
} while(1);
```

# Figure 7.170 cont'd

# Project 7.22—DC Motor Control Projects—Simple Motor Drive

DC motors are used in many industrial, commercial, and domestic applications. In this project, a DC motor is controlled by rotating it in either the clockwise or anticlockwise direction.

A simplified electrical circuit diagram of a DC motor is shown in Figure 7.172.

The motor torque is proportional to the current through the motor:

T = K_T i. (7.2)

The back emf is given by

V_e = K_e w, (7.3)

Where w is the motor angular speed (radians per second). We can write the following formula for the motor circuit:

V - V_e = Ri + L di/dt (7.4)

or

V = Ri + L di/dt + K_e w. (7.5)

At the same time,

T = J dw/dt. (7.6)