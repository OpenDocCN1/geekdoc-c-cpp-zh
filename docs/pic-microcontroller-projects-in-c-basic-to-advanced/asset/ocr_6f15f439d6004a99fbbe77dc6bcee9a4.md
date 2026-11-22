![](bbox=[0.38, 0.08, 0.6, 0.56])

Figure 7.141: Bus Termination Methods.

termination, the ends of the bus is split and a single 60-$\Omega$ resistor is used as shown in Figure 7.141(b). Split termination provides reduced emission, and this method is gaining popularity. The biased split termination is similar to the split termination, but here, a voltage divider and a capacitor are used at each end of the bus. This method increases the EMC performance of the bus (Figure 7.141(c)).

There are basically four message frames in CAN: **data, remote, error, and overload** frames. The data and remote frames need to be set by the user. Other frames are set by the CAN hardware.

# Data Frame

The data frame is in two formats: standard and extended. The standard format has a 11-bit ID, and the extended format has a 29-bit ID. The data frame is used by the