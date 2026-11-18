![](bbox=[0.25, 0.08, 0.75, 0.33])

# Fig. 2. Procedures of Message Forwarding in Hole Detecting Phase

# Table 2. Det_Hole_Message Format

| Packet_type | Loc(x,y) | Sensor_type |
|---|---|---|

# Table 3. Det_Hole_Ack Format

| Packet_type | Grid(x,y) |
|---|---|

The packet format of the Det_Hole_Ack is shown in Table 3. Packet_type indicates the type of the packet. Grid (x,y) shows the transmitting grid number.
Sink modifies the flag field of GIT when received the Det_Hole_Ack message from grid head nodes as shown in Table 1. Sink marks the flag field as 1 if it received the Det_Hole_Ack message from corresponding grid. Assume that the transmission duration for transmitting message with range R is T. Sink set the timer as Ti when it receives the Det_Hole_Ack message, where i indicates the transmitted grid number. Fig. 3 shows the flowchart of hole detecting mechanism.

When sink receives the Det_Hole_Ack from grid head node from Grid (x,y), it updates the flag field with 1 in GIT and set timer firstly. After that, sink checks whether the Det_Hole_Ack from the neighboring grid is received before T1 + 2T. Sink updates the flag field of the corresponding grid with 0 in GIT if the Det_Hole_Acke did not receive in T1 + 2T. Otherwise, sink checks whether the corresponding flag field is set with 1 or not if the timer does not exceed T1 + 2T. The flag field will be set as 1 if it is not been set before. Besides, sink checks the GIT is completed or not. If not, sink continues to receive the Det_Hole_Ack from other grid head nodes. System will get into the hole recovering phase if the GIT is completed.