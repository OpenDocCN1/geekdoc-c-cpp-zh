# TABLE 4.1 Parameters Used

| Parameter | Definition |
| :--- | :--- |
| $s_m$ | Speed of the mobile system |
| $s_s$ | Speed of the server |
| $W$ | Amount of computation for the second part |
| $d_i$ | Amount of data |
| $B$ | Bandwidth |
| $P_m$ | Power consumed by the mobile system per unit time |
| $P_s$ | Power required to send data from the mobile system over the network |
| $P_j$ | Power consumed per unit time for executing instruction inside the server |

GPS, maps, accelerometers, and temperature sensors need to be analyzed together in order to obtain real-time information about a user's context. In many of these scenarios, the limited computing speeds of mobile systems can be enhanced by offloading.

The condition for offloading to improve performance can be formulated as follows [3]: Without loss of generality, the program can be divided into two parts: one part that must run on the mobile system and the other part that may be offloaded. This is a case of partial offloading. The first part may include user interface and the code that handles peripherals.

The parameters used in performance measurement and energy calculation are presented in Table 4.1.

The time to execute the second part on the mobile system is calculated as follows:

```
\( T = \frac{w}{s_m} \) (4.1)
```

If the second part is offloaded to a server having bandwidth \( B \), then sending \( d_i \) amount of data takes \( d_i/B \) seconds for sending the input data \( d_i \) ignoring the initial setup time for the network. Offloading can improve performance when execution, including computation and communication, can be performed faster at the server. The time to offload and execute the second part is given by Total time = Communication time + Computation time

```
\( T = \frac{d_i}{B} + \frac{w}{s_s} \) (4.2)
```

where \( (d_i/B) \) is the communication time \( (w/s_s) \) is the computation time at the server side

Offloading will improve performance if the following condition holds:

```
\( T > T' \Rightarrow \frac{w}{s_m} > \left( \frac{d_i}{B} + \frac{w}{s_s} \right) \Rightarrow w \left( \frac{1}{s_m} - \left( \frac{1}{s_s} \right) \right) > \frac{d_i}{B} \) (4.3)
```