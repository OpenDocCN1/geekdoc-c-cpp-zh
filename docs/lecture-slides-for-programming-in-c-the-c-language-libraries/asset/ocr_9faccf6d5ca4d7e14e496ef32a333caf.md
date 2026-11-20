+   fixed-point representation: radix point remains fixed at same position in number

+   if radix point fixed to right of least significant digit position, integer format results

| Integer Format | $a_{n-1} a_{n-2} \cdots a_1 a_0 \cdot$ |

+   if radix point fixed to left of most significant digit position, purely fractional format results

| Fractional Format | $\cdot a_{n-1} a_{n-2} \cdots a_1 a_0$ |

+   fixed-point representations quite limited in range of values that can be represented

+   numbers that vary greatly in magnitude cannot be represented easily using fixed-point representations

+   one solution to range problem would be for programmer to maintain scaling factor for each fixed-point number, but this is clumsy and error prone