```
1 #include <math.h>
2 #include <stdio.h>
3
4 #define EPSILON 1.e-5
5
6 main() {
7   double a = 0., b = M_PI, c;
8   double delta = fabs(a - b);
9   int i = 1;
10  printf("This program solves "
11         "the equation cos(x)=0 in (0, PI)\n");
12  while (delta > EPSILON) {
13    double p;
14    c = 0.5 * (a + b);
15    p = cos(a) * cos(c);
16    if (p > 0.) {
17      a = c;
18    } else if (p < 0.) {
19      b = c;
20    } else {
21      a = b = c; /* exact solution */
22    }
23    printf("Iteration n. %d: Xd = %f\n", i++,
24           0.5 * (a + b));
25    delta = fabs(a - b);
26  }
27  printf("The found solution is equal to: %f\n", c);
28  printf("The exact solution is equal to: %f\n", 0.5 * M_PI);
29  printf("The difference is equal to : %e\n",
30         fabs(0.5 * M_PI - c));
31 }
```

# Listing 4.8 Use of the while construct to solve an equation with the bisection method.

Note that the variable p is only used inside the cycle. Therefore, it makes sense to define it inside the block it defines (Section 3.2). The area in which a variable is “visible” is called its scope. The variable p may be used inside its scope defined by the block. Whereas, outside of the block, it is as if it did not exist. It is even possible to define another variable with the same name in the main environment. This is not a good idea though as it might cause confusion, however there are cases in which this is even recommendable (e.g. when different variables have the same meaning). The variable p is said to be local.

Depending on the value of p, the new value is assigned to either a or b, as established by the algorithm. During a cycle, the value of delta is recalculated until the condition of the while statement is satisfied. If p_i = 0 (line 20), the solution found is exact. In this case the interval (a_i, b_i)