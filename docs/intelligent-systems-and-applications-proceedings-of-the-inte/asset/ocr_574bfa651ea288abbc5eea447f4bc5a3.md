![](bbox=[0.12, 0.08, 0.9, 0.34])

Fig. 4. The proposed security assessment environment design

# 3.1 Optical Probe Test

In the Fig. 4, the test host will connect to the smart meter's optical port with an ANSI Type 2 optical probe communication line. A smart meter security test framework, which is called Termimeter [9], will be used during this test. The Termimeter framework is an open source project, which implements the C12.18 and C12.19 communication protocol, for security testing of smart meters.

The goal of this test is to test if the target smart meter possesses the resilience against brute force attacks aiming at the security data in the smart meter. It is noteworthy that this test will not only try to read but also rewrite the smart meter table for further assessment of the security risk about the smart meter communication.

# 3.2 Bus Snooping

In this testing, the target will be tested with a Bus Pirate device and Bus Pirate cable, which are attached to the pins of EEPROM, to sniff and dump the memory data in the smart meter.

This test tries to discover the information leakage risk when the smart meter is operating. Fig. 5 shows how to use a Bus Pirate and Bus Pirate cable to hook the pins of a chip.