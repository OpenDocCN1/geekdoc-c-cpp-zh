![](bbox=[0.13, 0.11, 0.87, 0.57])

Figure 7.13 Event e3 causes broadcast output k to motor and light beam sensor.

In Figure 7.13, the end of up track event (e3) moves the system from s6: Door Opening to s1: Door Up and generates the broadcast event k. In the Motor orthogonal region, broadcast event k causes the transition from s5: motor driving up to s6: motor off. In the Light Beam Sensor orthogonal region, broadcast event k causes a transition from s11: path interrupted to s8: light beam sensor disabled. At this point the system is event quiescent for an indefinite time interval. All of this is summarized in the execution table for this scenario (Table 7.7).