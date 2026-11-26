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
8   x = L * ((double)rand48() / RAND_MAX;
9   y = L * ((double)rand48() / RAND_MAX;
10  z = L * ((double)rand48() / RAND_MAX;
11  if ((x * x + y * y + z * z) < (R * R)) {
12    k++;
13  }
14 }
15 V = (double)(L * L * L) * k / N;
```

Listing 8.6 Computing a volume with the Monte Carlo method. In this example the volume of the space region defined by the system (8.33) is computed.

The symbol L represents the edge of the cube, while N is the number of points which need to be extracted. R is the radius of the sphere. In the cycle we extract N sets, consisting of three values each, contained in the integration volume. The variable k counts the points falling inside the sphere volume. Therefore, the volume is estimated as prescribed.

It is not difficult to extend the method to the multiple integral of any other function. Suppose, for example, we need to determine the mass of