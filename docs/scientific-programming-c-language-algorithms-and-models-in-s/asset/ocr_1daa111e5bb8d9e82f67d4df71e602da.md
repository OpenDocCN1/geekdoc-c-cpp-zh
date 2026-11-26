one interval to the left. More synthetically, we can write:

```
P (right) = \frac{1}{2} = P (displacement = +1) ,
P (left) = \frac{1}{2} = P (displacement = -1) .
(12.1)
```

Each trajectory is different from the others as the motion of the walker is determined by extracting random numbers. Rather than studying such a motion single trajectory, it is therefore more interesting to analyze the average properties typical for this kind of dynamical process. For instance, the fact that the walker reached a certain position after twenty steps during his last journey, does not give us much information on what might happen during his next trip. Instead, it is more interesting to analyze the average distance the walker has traveled from the starting point after a certain number of steps. Average values mathematically correspond to expected values under the probability distribution P and they are represented with angular brackets \(\langle . \rangle\). It is easy to compute the expected value of the displacement of the traveler at a given time, or the expected value of its square. Since we assume that at each successive time step a shift \(\Delta x\) in the position occurs, which takes the values \(\pm 1\) with equal probability, we have

```
\(\langle \Delta x \rangle = \frac{1}{2}((+1) + (-1)) = 0 , \quad \langle \Delta x^2 \rangle = \frac{1}{2}((+1)^2 + (-1)^2) = 1 .\)
```

Let \(r_t\) be the increment of the traveler position at time \(t\). Thus, the value of \(r_t\) can be \(\pm 1\). In order to obtain the expected values, we actually compute the average values of the random variable \(r_t\). In practice, averaging comes down to repeating the traveler evolution several times, using different random numbers, then sum the results of these different histories and divide the latter by the number of histories considered. Therefore, we have

```
\(\langle r_t \rangle = \frac{1}{2}((+1) + (-1)) = 0 , \quad \langle r_t^2 \rangle = \frac{1}{2}((+1)^2 + (-1)^2) = 1 . \quad (12.2)\)
```

The walker position at time \(t + 1\) is obtained from the position at the previous time step, \(t\), incremented by the (positive or negative) displacement which occurred at time \(t\):

```
\(x_{t+1} = x_t + r_t .\)
```

If we square the previous expression and consider the expected value of both members, we have

```
\(\langle x_{t+1}^2 \rangle = \langle x_t^2 \rangle + 2 \langle x_t r_t \rangle + \langle r_t^2 \rangle .\)
```

Note that \(x_t\) does not depend on \(r_t\), but only on all other random increments up to time \(t - 1\), i.e., on \(r_0, r_1, ..., r_{t-1}\). Thus, the random variable \(r_t\)