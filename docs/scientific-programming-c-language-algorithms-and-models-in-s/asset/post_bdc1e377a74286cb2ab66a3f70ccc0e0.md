
To estimate the value of $I$ it is enough to extract a number $N$ of points $x_i \in [a, b]$, with a certain probability distribution $P(x)$ and compute the average value of $s_i = f(x_i)/P(x_i)$. In the limit $N \to \infty$ the method is independent on the particular choice of the distribution $P(x)$. So, we can choose it to be a simple one, such as the uniform distribution$^6$

\[P(x) = \begin{cases} c & : x \in [a, b], \\ 0 & : x \notin [a, b], \end{cases}\]

where, due to (8.31), we have that the constant $c = 1/(b - a)$.

In Section 5.5 we learned how to generate pseudo-random numbers. It is easy to create a simple function performing an integration with the Monte Carlo method, as the one of Listing 8.5. On line 7 of Listing 8.5 a pseudo-random number comprised between a and b is generated. On the next line, the values of the function in the N extracted points are summed and accumulated in the variable S. Since the selected distribution is constant and equal to $C = (b - a)^{-1}$, we just need to divide the variable S by $C$ to obtain the sum $s(x_i)$ and divide by N to obtain the average (line 10).

```
1 double mcIntegration(double a, double b, int N,
2                     double (*f)(double)) {
3   int i;
4   double S = 0.;
5   double x;
6   for (i = 0; i < N; i++) {
7     x = a + (b - a) * (double)rand48() / (double)RAND_MAX;
8     S += (*f)(x);
9   }
10  return S * (b - a) / N;
11}
```

## Listing 8.5 Monte Carlo integration.

Of course, before calling the mcIntegration function, we need to initialize the random number generator with a call to srand(unsigned int seed). We only need to do this once to avoid generating non-random sequences. A very common error consists in initializing the random number generator in the function, or even worse, in the integration cycle.

If the seed is fixed, the generator always returns the same number sequence. Instead, if the seed is computed with an algorithm or with the value returned by the `time(0)` function, the numbers could be different (however, they may not be randomly distributed).

## Hands on 8.7 - The Monte Carlo method

![](img/570d1241c963f2cc16893c13be889b10_262_0.png)

Write a program evaluating the integrals of the Hands On exercise 8.5 with the Monte Carlo method. Vary the number N of points and write the values of N and the corresponding integrals I(N) to a file. Plot I(N) as a function of N and observe how I(N) oscillates above and below the true value of the integral, though the fluctuations diminish as N increases. Perform a linear regression on the obtained data. What do you expect for the value of the intercept? What about the slope?

### 8.3.1 Multiple integrals

In case we need to integrate a function of one variable, the Monte Carlo method is rather efficient with respect to deterministic methods. Already the simple rectangle method converges much faster.

This is not the case for multiple integrals, for which the Monte Carlo methods are successful. The reason is that the error decreases as \(1/\sqrt{N}\) independently of the number of dimensions of the integral. Moreover, it is rather easy to write a stochastic algorithm for multiple integrals, while it is much more complicated with deterministic methods. Indeed, in order to evaluate the volume of a complicated shape, such as the intersection of a sphere of radius \(R\) with its center in \((0,0,0)\) and a cube with edge length 2 with its center in \((1,1,1)\), we would need to carry out the integral

\(\iiint_{\Omega} dx dy dz, \quad (8.32)\)

where \(\Omega\) represents the limits of integration, which cannot be expressed easily, but with a system of equations:

\(\left\{\begin{array}{l} x^2 + y^2 + z^2 < R^2, \\ 0 < x < 2, \\ 0 < y < 2, \\ 0 < z < 2. \end{array}\right. \quad (8.33)\)

This integral is easy to evaluate, even with a deterministic method (passing, for example, to cylindrical coordinates). However, this is a particularly simple case we selected to show a method which, instead, is completely general. With the Monte Carlo method it is easy to evaluate the integral (8.32). It is enough to extract $N$ random points distributed in a uniform way in a cube of volume $V$ containing the one which is to be integrated. We then determine the wanted integral as

$I = V \frac{k}{N}$

where $k$ is the number of points contained inside the volume to be integrated. For example, the volume $V_{S \cap C}$ of the portion of the sphere $S$ of radius $R=1$ intersecting the cube $C$ with edge length 2 centered in $(1, 1, 1)$, manifestly is

$V_{S \cap C} = \frac{14}{8 \cdot 3} \pi R^3 \simeq 0.523904$ .

The few lines of code of Listing 8.6 are enough to compute it numerically with the Monte Carlo method.

```
1 #define L   2
2 #define R   1
3 #define N 10000
4 ...
5 double x, y, z, V;
6 int i = 0, k = 0;
7 for (i = 0; i < N; i++) {
8   x = L * (double)rand48() / (double)RAND_MAX;
9   y = L * (double)rand48() / (double)RAND_MAX;
10  z = L * (double)rand48() / (double)RAND_MAX;
11  if ((x * x + y * y + z * z) < (R * R)) {
12    k++;
13  }
14 }
15 V = (double)(L * L * L) * k / N;
```

Listing 8.6 Computing a volume with the Monte Carlo method. In this example the volume of the space region defined by the system (8.33) is computed.

The symbol L represents the edge of the cube, while N is the number of points which need to be extracted. R is the radius of the sphere. In the cycle we extract N sets, consisting of three values each, contained in the integration volume. The variable k counts the points falling inside the sphere volume. Therefore, the volume is estimated as prescribed.

It is not difficult to extend the method to the multiple integral of any other function. Suppose, for example, we need to determine the mass of a body with variable density \(\rho = \rho(x, y, z)\), shaped as a sphere of radius \(R = 1\). The integral we need to evaluate in this case is: \(\iiint_{\Omega} dx \, dy \, dz \, \rho(x, y, z),\) (8.34) where \(\Omega\) represents the constraint \(x^2 + y^2 + z^2 \le 1\). Whichever is the expression of \(\rho\), to compute that mass it is enough to extract \(N\) points \(\vec{x}_i = (x_i, y_i, z_i)\) uniformly distributed within a cube of size 2 containing the sphere. If the point \(\vec{x}_i\) is contained by the latter, the value of \(\rho(\vec{x}_i)\) is added to the variable \(k\). You can still use the symmetry properties of the problem, if any, to reduce the number of points \(\vec{x}_i\) to generate. For example, if \(\rho\) is spherically symmetric, you can compute the mass of 1/8 of the sphere and multiply the result by 8.

## Hands on 8.8 - Integrating with the Monte Carlo method

![](img/570d1241c963f2cc16893c13be889b10_264_0.png)

Repeat the Hands On exercise 8.5 with the Monte Carlo method. Verify whether the error varies as \(1/\sqrt{N}\) (remember the value of the integral itself is a random variable and to estimate the error we need to repeat the evaluation many times in the same conditions to compute its variance). Apply the Monte Carlo method to evaluate the multiple integral given in (8.34) assuming a constant density. Compare the value with the expected one (if \(\rho\) is constant the mass is proportional to the sphere volume).

## PART 2
Advanced programming and simple algorithms

This page intentionally left blank

## Integrating differential equations

> If a non-negative quantity was so small that it is smaller than any given one, then it certainly could not be anything but zero.
> Leonhard Euler.

In this chapter we discuss how to numerically integrate differential equations: we consider the basic example of a harmonic oscillator. When introducing the different methods of numeric integration we focus on how to control the systematic error due to the discretization of the time interval. In particular, we consider the simple and basic methods of Euler and of Euler-Cromer. We analyze their merits and limitations. We learn how to organize data inside a construct of the type `struct`. We discuss a code that solves numerically the equations of motion of a harmonic oscillator.

In this chapter we discuss concepts that are particularly important: the numeric integration of differential equations is fundamental to study many physical, chemical, biological and geological phenomena, and to analyze static structures and electronic circuits.

### 9.1 The harmonic oscillator

We are now ready to discuss a first, rather easy, yet very important application of scientific programming, namely the harmonic oscillator. We examine how to numerically integrate its equations of motion. We discuss a number of potential problems and difficulties: this helps us to approach this discussion on numerical integration. First of all, we introduce the
