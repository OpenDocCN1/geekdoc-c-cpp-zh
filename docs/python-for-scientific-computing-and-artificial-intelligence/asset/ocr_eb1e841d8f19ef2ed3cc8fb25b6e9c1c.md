```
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

# 19.2 THE CONTINUOUS HOPFIELD RNN

In 1984, Hopfield introduced the continuous Hopfield RNN [7] and it was demonstrated how an analog electrical circuit could behave as a small network of neurons with graded response. Hopfield derived a so-called Lyapunov function, used to check for stability, and employed the network as a content addressable memory. For more information on Lyapunov functions and stability, see [13], for example. Nowadays, these RNNs can be used to solve some classification and optimization problems, where the critical points of the dynamical system are the solutions to the problem. In [8], for example, Hopfield used his networks to solve the travelling salesman problem, and