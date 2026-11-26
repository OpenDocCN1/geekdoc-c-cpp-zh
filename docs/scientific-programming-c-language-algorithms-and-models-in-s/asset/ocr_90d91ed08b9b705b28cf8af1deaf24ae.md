precision, $n \propto \ln(1/\varepsilon)$.

Let us consider the triplet of points $(a, c, b)$ before the iteration. We call $w = (c-a)$ the distance between the internal point and the closest interval endpoint; the distances are measured in units of $(b-a)$. In Figure 18.1 we show the case in which $c$ is closer to $a$ than to $b$, but the argument is perfectly valid also the case $c$ were closer to $b$ than to $a$. The position of $x$ is determined by requiring the two possible resulting intervals have the same length,

$(x-a) = (b-c) \Rightarrow x = a+b-c.$

From this, we have that $(b-x) = w$ and $(x-c) = 1-2w$. Note that $x$ is the symmetric point of $c$ with respect to the centre of the interval $(a, b)$. 

The exact value of $w$ is derived imposing that the two possible intervals after the iteration have to be similar to the interval before the iteration. In particular, we need to store the fraction of the interval between the internal point and the endpoint closest to it, which before the iteration is equal to $w$ and after to

$w' = \frac{1-2w}{w+(1-2w)} = \frac{1-2w}{1-w}.$ (18.2)

In Figure 18.1 we show all distances between consecutive couples of points, in units of $(b-a)$, from which we can easily derive the expression (18.2) for $w'$. The equality $w' = w$ determines the value of $w$ by means of the following equation

$\frac{1-2w}{1-w} = w \Rightarrow w^2 - 3w + 1 = 0 \Rightarrow w = \frac{3 \pm \sqrt{5}}{2}.$

As $w < 1/2$, only one of the two solutions can be accepted: $w = w^* \equiv \frac{3-\sqrt{5}}{2} \simeq 0.381966$. Thus, an iteration produces a segment fraction given by $\lambda = 1 - w = \frac{\sqrt{5}-1}{2} \simeq 0.61803$.

The fraction $\lambda = 1-w \simeq 0.61803$ of the interval (i.e., the largest one of the two) is called the *golden section* or *golden ratio*:

$\frac{1}{1-w} = \frac{1-w}{w}.$

Hence, the name of this method to search for the minimum, namely *golden section rule*.