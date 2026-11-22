![](bbox=[0.26, 0.08, 0.71, 0.18])

Figure 7.131: LIN Bus with One Master and Three Slaves.

The LIN bus is a low-cost serial protocol that can easily be implemented with microcontrollers having UART modules. The bus consists of a master and typically up to 16 slaves. All messages are initiated by the master with an identifier. The slave with the matching identifier replies to the message. As a result of this two-way communication, there is no collision on the bus. In typical applications, the master is a microcontroller requesting information or sending commands to a slave. The slaves are typically sensors or actuators that respond to the commands sent by the master.

Compared to the CAN bus, the LIB bus has the following advantages and disadvantages:

+   - The LIN bus has maximum data rate of 19,200 bps, while the CAN bus is much faster, up to 1 Mbps.
+   - The LIN bus is limited to 16 nodes (1 master and up to 15 slaves). The CAN bus can have up to 128 nodes.
+   - The LIN can is a single-wire bus (plus the chassis), while the CAN bus is a two-wire bus.
+   - The LIN bus is much cheaper to implement than the CAN bus.

The LIN bus can be up to 40 m long and is typically used in the following components of vehicles:

+   - Vehicle doors, central locking system, mirrors.
+   - Vehicle light sensor, sun roof, light control.
+   - Seat heater, occupancy sensor, seat motors.
+   - Small engine controls, such as cruise control, wiper, turn indicator, climate control, small motors, sensors, steering wheel.

Figure 7.131 shows a typical LIN bus implementation with one master and three slaves.

# The LIN Protocol

The LIN protocol can be implemented with any microcontroller that supports a UART module. The protocol consists of frames, where each frame has two