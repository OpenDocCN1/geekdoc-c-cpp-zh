Solution. To find the critical points, set \(\dot{x} = \dot{y} = 0\), and use the solve command in Python:

```
from sympy import *
x , y = symbols('x y')
solve([x*(1-x/7)-6*x*y/(7+7*x),0.2*y*(1-0.5*y/x)] , [x,y])
```

The solutions are \(A = (1, 2)\), \(B = (7, 0)\) and \(C = (-7, -14)\). Straight away, we can discard the critical point \(C\), as we can only have populations greater than or equal to zero.

The Jacobian matrix can be computed with Python using the program below.

```
# Program_6c.py: Determining the stability of critical points.
from sympy import symbols , diff , Matrix
x , y = symbols("x y")
P , Q = x*(1-x/7)-6*x*y/(7+7*x) , 0.2*y*(1-0.5*y/x)
J = Matrix([ [diff(P,x),diff(P,y)] , [diff(Q,x),diff(Q,y)] ])
JA=J.subs([(x,1),(y,2)])
eigJA=JA.eigenvals()
print(eigJA)
JB=J.subs([(x,7),(y,0)])
eigJB=JB.eigenvals()
print(eigJB)
```

Therefore, the eigenvalues of the critical point at \(A\) are: \(\lambda_1 = 0.0429 - 0.3353i\), with real part \(0.0429\), and \(\lambda_2 = 0.0429 + 0.3353i\), with real part \(0.0429\), and the critical point \(A\) is unstable. The eigenvalues of the critical point at \(B\) are: \(\lambda_1 = -1\), and \(\lambda_2 = 0.2\), and the critical point \(B\) is unstable.

```
# Program_6d.py: Plot time series and a phase portrait.
import numpy as np
from scipy import integrate
import matplotlib.pyplot as plt
# The Holling-Tanner model.
def Holling_Tanner(X, t=0):
    # here X[0] = x and X[1] = y
    return np.array([ X[0]*(1-X[0]/7)-6*X[0]*X[1]/(7+7*X[0]) , \\
    0.2*X[1]*(1-0.5*X[1]/X[0]) ])
t = np.linspace(0, 200, 1000)
Sys0 = np.array([7, 0.1]) # Initial values: x0 = 7, y0 = 0.1.
X, infodict = integrate.odeint(Holling_Tanner,Sys0,t,full_output=True)
x,y = X.T
fig = plt.figure(figsize=(15,5))
fig.subplots_adjust(wspace = 0.5, hspace = 0.3)
```