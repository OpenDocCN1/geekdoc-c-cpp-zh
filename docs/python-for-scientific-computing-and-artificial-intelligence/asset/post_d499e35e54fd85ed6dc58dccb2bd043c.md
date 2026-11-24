
```python
# Program_19a.py: The Hopfield network used as a memory.
from sympy import Matrix, eye
import random
# The fundamental memories:
x1,x2,x3 = [1, 1, 1, 1, 1] , [1, -1, -1, 1, -1] , [-1, 1, -1, 1, 1]
X = Matrix([x1, x2, x3])
W = X.T * X / 5 - 3*eye(5) / 5
print('W = ' , W)
# The hsign function.
def hsgn(v, x):
    if v > 0:
        return 1
    elif v == 0:
        return x
    else:
        return -1
# Choose the elements at random.
L = [0, 1, 2, 3, 4]
n = random.sample(L, len(L))
# Input vector.
xinput = [1, -1, -1, 1, 1]
xtest = xinput
for j in range(4):
    M = W.row(n[j]) * Matrix(xtest)
    xtest[n[j]] = hsgn(M[0], xtest[n[j]])
if xtest == x1:
    print('Net has converged to X1')
elif xtest == x2:
    print('Net has converged to X2')
elif xtest == x3:
    print('Net has converged to X3')
else:
    print('Iterate again: May have converged to spurious state')
```

## 19.2 THE CONTINUOUS HOPFIELD RNN

In 1984, Hopfield introduced the continuous Hopfield RNN [7] and it was demonstrated how an analog electrical circuit could behave as a small network of neurons with graded response. Hopfield derived a so-called Lyapunov function, used to check for stability, and employed the network as a content addressable memory. For more information on Lyapunov functions and stability, see [13], for example. Nowadays, these RNNs can be used to solve some classification and optimization problems, where the critical points of the dynamical system are the solutions to the problem. In [8], for example, Hopfield used his networks to solve the travelling salesman problem, and in 2017, a divide-and-conquer strategy was adopted to improve the model [4]. Using Kirchhoff's circuit laws, Hopfield derived the following differential equations:

```
\frac{d}{dt}\mathbf{x}(t) = -\mathbf{x}(t) + W\mathbf{a}(t) + \mathbf{b}, \quad (19.2)
```

where \(\mathbf{x}(t)\) is a vector of neuron activation levels, \(W\) is the weight matrix, representing synaptic connections, \(\mathbf{b}\) are the biases, \(\mathbf{a}(t) = \phi(\mathbf{x}(t))\) are the nonlinear input/output activation levels, and \(\phi\) is an activation function. Hopfield derived the following theorem for stability properties.

### Theorem 19.1. A Lyapunov function for the \(n\)-neuron Hopfield network defined by equation (19.2) is given by

```
\(V(\mathbf{a}) = -\frac{1}{2}\mathbf{a}^T W \mathbf{a} + \sum_{i=1}^n \left( \int_0^{a_i} \phi^{-1}(u) du \right) - \mathbf{b}^T \mathbf{a} \quad (19.3)\)
```

as long as

- 1. \(\phi^{-1}(a_i)\) is an increasing function, that is,

```
\(\frac{d}{da_i}\phi^{-1}(a_i) > 0, \quad \text{and}\)
```

- 2. the weight matrix \(W\) is symmetric.

Consider the following two-neuron example.

### Example 19.2.1. A schematic of a two-neuron Hopfield RNN is shown in Figure 19.2. Suppose that

```
\(\frac{dx}{dt} = -x + 2\left(\frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi x}{2}\right)\right), \quad \frac{dy}{dt} = -y + 2\left(\frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi y}{2}\right)\right). \quad (19.4)\)
```

Use Hopfield's theorem to determine a suitable Lyapunov function for system (19.4) and plot a surface and contour plot of this function when \(\gamma = 0.7\). How many stable states are there?

### Solution. From equation (19.4),

```
\(W = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}, \mathbf{b} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}, a_1(t) = \frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi x}{2}\right), a_2(t) = \frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi y}{2}\right).\)
```

A Lyapunov function, derived using equation (19.3), is given by

```
\(V(\mathbf{a}) = -\frac{1}{2}(a_1 \ a_2) \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} \begin{pmatrix} a_1 \\ a_2 \end{pmatrix} + \int_0^{a_1} \phi^{-1}(u) du + \int_0^{a_2} \phi^{-1}(u) du - (0 \ 0) \begin{pmatrix} a_1 \\ a_2 \end{pmatrix}.\)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_292_0.png)

Figure 19.2 A two-neuron Hopfield network, where $x$ and $y$ denote the activation levels of the neurons.

Therefore,

$V(a_1, a_2) = - (a_1^2 + a_2^2) - \frac{4}{\gamma \pi^2} (\log(\cos(\pi a_1 / 2)) + \log(\cos(\pi a_2 / 2))). \quad (19.5)$

Program_19b.py produces the contour plot in Figure 19.3(a) and the surface plot in Figure 19.3(b). Note that the $V$-range is $-0.2 \le V \le 0$, there is one local maximum and there are four local minima, indicating four stable points for the Hopfield RNN.

```
# Program_19b.py: Contour and surface plots of the Hopfield Lyapunov
# function. Run in Spyder, in the Console window, type >>> matplotlib
# qt5. You can then rotate the 3D figures.
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits import mplot3d
gamma = 0.7
def flux_qubit_potential(x,y):
    return - (x*x+y*y*2) - (4/(gamma*np.pi*2)) * \\
    (np.log(np.cos(np.pi*x/2)) + np.log(np.cos(np.pi*y/2)))
y=np.linspace(-1,1,60)
x=np.linspace(-1,1,60)
X,Y=np.meshgrid(x,y)
Z=flux_qubit_potential(X,Y).T
fig=plt.figure(figsize = (10,10))
plt.subplot(1,2,1)
ax=fig.add_subplot(1,2,1,projection='3d')
p=ax.plot_wireframe(X, Y, Z, rstride=3, cstride=3)
ax.plot_surface(X,Y,Z,rstride=3,cstride=3,alpha=0.1)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_293_0.png)

Figure 19.3 (a) A contour plot of the Lyapunov function (19.5). (b) The corresponding surface plot wireframe, which has one local maximum and four local minima. A wireframe is used in order to see through the surface. Readers can rotate the three-dimensional image in Spyder.

```
ax.set_xlim3d(-1, 1);
ax.set_ylim3d(-1, 1);
ax.set_zlim3d(-0.2, 0.0);
ax.set_xlabel("$a_1$", fontsize = 15)
ax.set_ylabel("$a_2$", fontsize = 15)
ax.set_zlabel("$V$", fontsize = 15)
plt.tick_params(labelsize = 15)
plt.show()
plt.subplot(1,2,2)
plt.contour(X,Y,Z,[-0.1,-0.06,-0.05,-0.04,-0.02,-0.01,0.05])
plt.xlabel(r"$a_1$",fontsize=15)
plt.ylabel(r"$a_2$",fontsize=15)
plt.tick_params(labelsize=15)
plt.show()
```

## 19.3 LSTM RNN TO PREDICT CHAOTIC TIME SERIES

In 1997, Hochreiter and Schmidhuber invented the LSTM architecture [5] which partially solved the vanishing gradient problem when using backpropagation in RNNs. Figure 19.4(a) shows a single-unit RNN, where the output of a particular layer is fed back to the input to predict the output layer. The middle layer can consist of multiple hidden layers as shown in Figure 19.4(b), which shows the configuration of a LSTM unit. The data in a LSTM unit can be stored, written, or read, by means of gates that open and close. The sigmoid functions maintain values between 0 and 1, and help the network update or forget the data. The tanh functions regulate data flowing through the network and are used to avoid information fading. For more details, see [5].

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_294_0.png)

Figure 19.4 (a) A single-unit RNN, where \(x_t, h_t, y_t\) are the input, hidden, and output states, respectively. (b) A LSTM recurrent unit, where \(c_t, h_t\) are the cell and hidden states, respectively. The \(\sigma_1, \sigma_2, \sigma_3\) neurons act as forget, input, and output gates, respectively. The \(\sigma_1, \phi_2\) neurons act as a candidate for cell state update, and updated cell state, to help determine the new hidden state, respectively. Note that \(\sigma_{1,2,3}\) are sigmoid functions and \(\phi_{1,2}\) are tanh functions.

### Example 19.3.1. Use Keras, TensorFlow, and LSTM units to predict chaotic time series generated by the logistic map function, \(f_\mu(x) = \mu x(1-x)\), when \(\mu = 4\).

### Solution. Program_19c.ipynb lists the code for producing the plots in Figures 19.5 to 19.8. Figure 19.5 shows the chaotic time series, recall that chaos is defined as random, unpredictable behavior. Figure 19.6 shows the loss curve for the 80% training data (blue curve), and the validation loss curve for the 20% testing data (orange curve). The RNN performs very well after about 28 epochs, and there is no evidence of over-fitting. Figure 19.7 shows the historical, true and predicted values of the chaotic time series. Finally, Figure 19.8 is a zoom-in of Figure 19.7. The results are remarkable. The obvious question then is: Can this be applied to real-world data? The next section shows that indeed it can!

```
# Program_19c.ipynb: Predicting chaotic time series using a LSTM
# RNN, Keras, and TensorFlow.
import tensorflow as tf
from tensorflow import keras
import pandas as pd
import numpy as np
import seaborn as sns
from pylab import rcParams
import matplotlib.pyplot as plt
```
