# Table 15.2 Transition probabilities for each sequence of workout sets.

| Set | Cycle | Gym | Run | Swim | Total |
|---|---|---|---|---|---|
| Cycle | 1/10 | 1/10 | 1/10 | 1/10 | 1 |
| Gym | 1/5 | 1/5 | 2/5 | 1/5 | 1 |
| Run | 1/8 | 1/8 | 1/8 | 1/8 | 1 |
| Swim | 2/17 | 1/17 | 2/17 | 1/17 | 1 |

The transition matrix corresponding to Table 15.2 is given by:

T = \begin{pmatrix} 2/10 & 4/10 & 1/10 & 3/10 \\ 1/5 & 1/5 & 2/5 & 1/5 \\ 1/8 & 1/8 & 1/8 & 1/8 \\ 1/17 & 4/17 & 1/17 & 1/17 \end{pmatrix} . (15.3)

```
# Program_15b.py: Markov Chain.
import numpy as np
import matplotlib.pyplot as plt
T = np.array([[2/10,4/10,1/10,3/10], \
    [1/5,5/15,8/15,1/15], \
    [5/18,9/18,3/18,1/18], \
    [3/17,6/17,2/17,6/17]])
n = 20
v=np.array([[0.25, 0.25, 0.25 , 0.25]])
print(v)
vHist = v
for x in range(n):
    v = np.dot(v , T).round(2)
    vHist = np.append(vHist , v , axis = 0)
    if np.array_equal(vHist[x] , vHist[x-1]):
        print("Steady state after " , x , "iterations.")
        break
plt(v)
plt.rcParams["font.size"] = "14"
plt.xlabel("Number of iterations")
plt.ylabel("Probabilitties")
plt.plot(vHist)
#plt.rcParams["linecolor"]
plt.legend(["$p_1$","$p_2$","$p_3$","$p_4$"],loc="best")
plt.show()
```