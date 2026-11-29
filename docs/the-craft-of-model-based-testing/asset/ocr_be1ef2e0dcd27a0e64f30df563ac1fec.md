![](bbox=[0.13, 0.11, 0.87, 0.58])

Figure 7.9 Event e1 causes broadcast output a to a motor and light beam sensor.

moves to state s12: light beam sensor idle, which is a substrate of s11: light beam sensor enabled. As a result of event e1, the active states are s5, s8, and s12, and the system is event quiescent. At this point, any of three events could occur in the door orthogonal region, e1, the control signal, e2, the end of down track reached, or e4, the light beam interruption. There is a problem with time in state s5. The state describes the door closing, and eventually, it will reach to e3: end of down track sensor, so it is probably more accurate to say that the system is temporarily event quiescent. (My garage door takes about 13 seconds to move from open to closed.)