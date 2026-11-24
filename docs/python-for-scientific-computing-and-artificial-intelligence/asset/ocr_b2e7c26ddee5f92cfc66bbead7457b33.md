![](bbox=[0.17, 0.08, 0.52, 0.24])

| x1 | x2 | y |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 1 | 1 |

Figure 17.3 (a) ANN for an OR gate. (b) Truth table for an OR gate.

Example 17.1.2. Figure 17.3(a) shows a simple ANN for the logic OR gate, and Figure 17.3(b) lists the corresponding truth table. Write a Python program to illustrate that the ANN does indeed act as a good approximation of an OR Gate using the sigmoid transfer function.

Solution. Program 17.7b.py shows that the ANN in Figure 17.3(a) gives a very good approximation of an OR gate. The output is OR(0,0)=4.5397868702434395e-05, OR(1,0)=0.9999546021312976, OR(0,1)=0.9999546021312976, OR(1,1)=0.9999999999999065.

```
# Program_17b.py: ANN for an OR Gate.
import numpy as np
w1 , w2 , b = 20 , 20 , -10
def sigmoid(v):
    return 1 / (1 + np.exp(-v))
def OR(x1, x2):
    return sigmoid(x1 * w1 + x2 * w2 + b)
print("OR(0,0)=", OR(0,0))
print("OR(1,0)=", OR(1,0))
print("OR(0,1)=", OR(0,1))
print("OR(1,1)=", OR(1,1))
```

The solutions for the AND problems, and OR gates are linearly separable and only one neuron is required to solve these problems, however, the solutions for the exclusive OR (XOR) gate are not linearly separable, and a hidden layer must be introduced. Figure 17.4(a) shows the ANN and Figure 17.4(b) displays the truth table for an XOR logic gate. Given that, w11 = 60, w12 = 80, w21 = 60, w22 = 80, w13 = -60, w23 = 60, b1 = -90, b2 = -40 and b3 = -30, and using the sigmoid transfer function, the ANN acts as an XOR logic gate. The reader is asked to verify this in the Exercises at the end of the chapter.