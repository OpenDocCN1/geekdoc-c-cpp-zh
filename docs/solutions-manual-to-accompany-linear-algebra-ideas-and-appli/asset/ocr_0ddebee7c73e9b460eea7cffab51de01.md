![](bbox=[0.29, 0.1, 0.71, 0.23])

FIGURE 6.10 “Close” functions.

and the coefficients $c_j$ are called Fourier coefficients. The proof is discussed in the exercises in the context of general scalar product spaces.

# Theorem 6.13 (Fourier Sine Theorem).

Let $f$ belong to $\mathcal{F}((-1, 1])$ and let $c_i$ be scalars for $i = 1, 2, ..., n$. Let $f_o = c_1 q_1 + c_2 q_2 + \cdots + c_n q_n$

where

$q_k(x) = \sin kx$

Then, setting $c_k = (f, q_k)$ yields the best approximation to $f$ by functions of the form $f_o$ in the sense that this choice of constants minimizes $\|f - f_o\|$.

Remark. The approximations to waves by pure tones that we have been discussing have a remarkable amount of physical reality. We showed that it is possible to use appropriate combinations of pure tones to find better and better approximations to our rasp. It turns out that in real life waves, such as our rasp, behave as if they somehow were produced by combining an infinite number of pure tones precisely as we have described. For example, suppose that we fed our rasp (the real one, not an approximation) into an audio system. All audio systems, no matter how good, can only reproduce sounds whose pitch lies within a certain range—a tone whose pitch is either too high or too low will not be reproduced. This means that some of the pure tones used in producing the rasp will not be heard. If the amplifier reproduces, say, the first four pure tones perfectly, while completely attenuating all others, the sound we hear would be precisely that described by the graph in Figure 6.8. In essence, our amplifier projects us down to the subspace of $\mathcal{F}((-1, 1])$ spanned by the first four pure tones.

The method we used to solve our synthesizer problem occurs in many different contexts.

# Definition 6.7

Let $\mathcal{V}$ be a vector space. A scalar product on $\mathcal{V}$ is a function $( , )$ that takes pairs of vectors from $\mathcal{V}$ and produces real numbers such that the properties (a)-(d) from Theorem 6.12 on page 336 hold, where $f, g,$ and $h$ now represent elements