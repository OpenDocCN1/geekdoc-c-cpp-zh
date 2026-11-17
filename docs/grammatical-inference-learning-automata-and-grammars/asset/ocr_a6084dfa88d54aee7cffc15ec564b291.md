# 5.4.3 Distances between automata

+   • The most general family of distances is referred to as the L<sub>n</sub> distances or distances for the norm L<sub>n</sub>. The general definition goes as follows:
+   
+   L<sub>n</sub>(D, D') = \left( \sum_{x \in \Sigma^*} |Pr_D(x) - Pr_{D'}(x)|^n \right)^{\frac{1}{n}} .

+   • For n=1 we get a natural distance also known as the L<sub>1</sub> distance, the variation or Manhattan distance, or distance for the norm L<sub>1</sub>.
+   
+   L<sub>1</sub>(D, D') = \sum_{x \in \Sigma^*} |Pr_D(x) - Pr_{D'}(x)| .

+   • And in the special case where n=2 we obtain:
+   
+   L<sub>2</sub>(D, D') = \sqrt{ \sum_{x \in \Sigma^*} (Pr_D(x) - Pr_{D'}(x))^2 } .

This is also known as the quadratic distance or the Euclidean distance. Notice that with n=2 the absolute values of the definition of L<sub>n</sub> vanish, which will allow computation to be easier.

+   • The following distance (sometimes denoted also as d<sub>k</sub> or d<sub>max</sub>) for the L\(_\infty\) norm is the limit when n \(\rightarrow \infty\) of the L<sub>n</sub>:
+   
+   L\(_\infty\)(D, D') = max<sub>x \(\in\) \Sigma<sup>*</sup></sub> |Pr<sub>D</sub>(x) - Pr<sub>D'</sub>(x)| .

When concerned with very small probabilities such as those that may arise when an infinite number of strings have non-null probability, it may be more useful to use logarithmic probabilities. In this way a string with very small probability may influence the distance because the relative probabilities in both distributions are very different. Suppose Pr<sub>1</sub>(x) = 10<sup>-7</sup> and Pr<sub>2</sub>(x) = 10<sup>-9</sup>, then the effect for L<sub>1</sub> of this particular string will be of 99. 10<sup>-9</sup> whereas for the logarithmic distance the difference will be the same as if the probabilities had been 10<sup>-1</sup> and 10<sup>-3</sup>.

```
d<sub>log</sub>(D, D') = max<sub>x \(\in\) \Sigma<sup>*</sup></sub> |log Pr<sub>D</sub>(x) - log Pr<sub>D'</sub>(x)| .
```

But the logarithmic distance erases all the differences between the large and the less large probabilities. A good compromise is the Kullback-Leibler divergence:

```
d<sub>KL</sub>(D, D') = \sum_{x \in \Sigma^*} Pr_{D'}(x) \cdot \log \frac{Pr_D(x)}{Pr_{D'}(x)} .
```

We set in a standard way that 0 log 0 = 0 and \frac{0}{0} = 1.

The Kullback-Leibler divergence is the sum over all strings of the logarithmic loss weighted down by the actual probability of a string. The divergence is an asymmetrical measure: the distribution D is used twice as it clearly is the 'real' distribution, the one that assigns the weights in the sum.