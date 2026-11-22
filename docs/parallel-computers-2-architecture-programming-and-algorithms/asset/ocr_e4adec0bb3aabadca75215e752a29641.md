![](bbox=[0.255, 0.105, 0.745, 0.485])

FIGURE 3.4 Parallel bit-slice addition.

where \(\tau_i\) is the time taken to catch the carry signal. The total time to complete the problem using the bit-slice approach is given by

```
\( T_b = \lceil N/b \rceil b(\tau_{FA} + \tau_i) \quad (3.4) \)
```

where \(\lceil ... \rceil\) denotes the integer ceiling function.

It can be seen that the time required in the bit-slice approach grows with \(N\), whereas the ripple-carry account grows with \(N/b\).

It is instructive to take into account the memory access times; for example, by adding the memory access time, \(\tau_M\), to both equations (3.1) and (3.3), the following ratio is obtained for the solution to this problem:

```
\( \frac{T_s}{T_b} = \frac{N[\tau_M + \tau_{FA} + 2(b-1)\tau_d]}{\lceil N/b \rceil b(\tau_M + \tau_{FA} + \tau_i)} \)
```

This simplifies, if \(N\) is an integral multiple of \(b\), to give:

```
\( \frac{T_s}{T_b} = \frac{\tau_M + \tau_{FA} + 2(b-1)\tau_d}{\tau_M + \tau_{FA} + \tau_i} \quad (3.5) \)
```

Obviously if \(\tau_M \gg \tau_d\) there is very little to be gained by the bit-slice approach. It seems very likely that this is the reason why the machines of the early