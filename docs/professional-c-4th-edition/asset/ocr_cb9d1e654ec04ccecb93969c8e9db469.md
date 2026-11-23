![](bbox=[0.1, 0.1, 0.58, 0.36])

FIGURE 20-1

The horizontal axis represents the range in which random numbers are generated. The graph clearly shows that all numbers in the range 1 to 99 are randomly chosen around 10,000 times, and that the distribution of the generated random numbers is uniform across the entire range.

The example can be modified to generate random numbers according to a normal distribution instead of a uniform distribution. Only two small changes are required. First, you need to modify the creation of the distribution as follows:

```
normal_distribution<double> dist(50, 10);
```

Because normal distributions use doubles instead of integers, you also need to modify the call to gen():

```
int rnd = static_cast<int>(gen());
```

Figure 20-2 shows a graphical representation of the random numbers generated according to this normal distribution.

![](bbox=[0.1, 0.67, 0.58, 0.91])

FIGURE 20-2