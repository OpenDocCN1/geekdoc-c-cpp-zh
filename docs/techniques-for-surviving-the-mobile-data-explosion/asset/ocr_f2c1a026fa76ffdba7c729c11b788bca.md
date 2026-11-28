Nevertheless, the specific nature of bandwidth in radio access network results in nuances in how it is implemented.

# 5.4.1 Rate Control

Rate control schemes, as described in Chapter 3, can be applied to radio access networks in order to deal with bandwidth shortage. The specific manner in which such a control can be implemented depends on the details of the technology used on the air.

Some of the radio-access protocols like GSM assign a fixed rate to any user who is connected on the network. Other radio-access protocols like LTE and WiMax allow a more dynamic assignment of portions of the bandwidth to the users, and they can be used to restrict users to a specific bandwidth. In the case of the latter, rate control can be implemented by appropriate configuration of the bandwidth limits that a user is allowed to have in the radio network. In the case of the former, any restrictions at the radio level will be hard to enforce, but one can put bandwidth restrictions at an upper layer of the protocol (e.g., at the IP network layer). This would have to be coupled with a scheme that will allow a specific number of users to be actively connected at any single instant in time.

Let us examine the different approaches by which such a rate control on the different users can be applied within a radio access network. In order to explain the approaches, we will model the end-to-end system of the radio access network as shown in Figure 5.8.

Figure 5.8 shows one mobile device accessing some data over the IP protocol. The packets flowing from the mobile device to a server in the Internet need to traverse three segments in the cellular network. The first segment is the link on the air between the mobile device and the equipment at the cell tower. On this segment, the format of the packets that are on the air would look like the diagram shown above the dotted cloud representing the air portion of

![](bbox=[0.12, 0.7, 0.88, 0.93])