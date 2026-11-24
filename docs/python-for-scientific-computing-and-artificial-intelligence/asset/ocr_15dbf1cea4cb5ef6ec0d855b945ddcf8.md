and

$$\frac{\partial Err}{\partial w_2} = (y_t - y) \times \sigma(o_1)(1 - \sigma(o_1)) \times \sigma(h_1).$$

The weight $w_2$ is then updated using the formula:

$$w_2 = w_2 - \eta \times \frac{\partial Err}{\partial w_2},$$

where $\eta$ is called the learning rate.

A similar argument is used to update $w_1$, thus:

$$\frac{\partial Err}{\partial w_1} = \frac{\partial Err}{\partial y} \frac{\partial y}{\partial w_1} = \frac{\partial Err}{\partial y} \times \frac{\partial y}{\partial o_1} \times \frac{\partial o_1}{\partial h_1} \times \frac{\partial h_1}{\partial w_1},$$

and

$$\frac{\partial Err}{\partial w_1} = (y_t - y) \times \sigma(o_1)(1 - \sigma(o_1)) \times w_2 \times \sigma(h_1)(1 - \sigma(h_1)) \times x_1.$$

The weight $w_1$ is then updated using the formula:

$$w_1 = w_1 - \eta \times \frac{\partial Err}{\partial w_1}.$$

**Example 17.2.1.** Consider the ANN displayed in Figure 17.4(a). Given that, $w_{11} = 0.2, w_{12} = 0.15, w_{21} = 0.25, w_{22} = 0.3, w_{13} = 0.15, w_{23} = 0.1, b_1 = b_2 = b_3 = -1, x_1 = 1, x_2 = 1, y_t = 0$ and $\eta = 0.1$:

+   (i) Determine the output $y$ of the ANN on a forward pass given that the transfer function is $\sigma(x)$.

+   (ii) Use the backpropagation algorithm to update the weights $w_{13}$ and $w_{23}$.

**Solution.** Program_17c.py gives $y = 0.28729994077761756$, and new weights $w_{13} = 0.1521522763401024$, and $w_{23} = 0.10215420563664182$. The reader will be asked to update the other weights in the Exercises.

```
# Program_17c.py: Simple Backpropagation.
import numpy as np
w11,w12,w21,w22,w13,w23 = 0.2,0.15,0.25,0.3,0.15,0.1
b1 , b2 , b3 = -1 , -1 , -1
yt , eta = 0 , 0.1
x1 , x2 = 1 , 1
def sigmoid(v):
    return 1 / (1 + np.exp(-v))
h1 = x1 * w11 + x2 * w21 + b1
h2 = x1 * w12 + x2 * w22 + b2
o1 = sigmoid(h1) * w13 + sigmoid(h2) * w23 + b3
y = sigmoid(o1)
```