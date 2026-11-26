```
#include <stdio.h>
#include <math.h>
double func(double);
double derivative(double (*)(double), double, double);

int
main( void )
{
  double epsilon = 1.;
  printf("epsilon\nderivata\n\n");
  while ( epsilon > 1.e-18 ) {
    printf("%e \t %g\n", epsilon, derivative(func, 1., epsilon));
    epsilon /= 10.;
  }
}

double func(double x) {
  return sqrt(x);
}

double derivative(double (*f)(double), double x, double epsilon) {
  return ( f(x + epsilon) - f(x) ) / epsilon;
}
```

# Listing 7.12 Computing the numerical derivative.

The function `derivative` computes the incremental ratio. Its input parameters are a pointer to the function `f`, for which we want to compute the derivative, the value of the variable with respect to which we want to perform the derivation, and the increment of the variable `epsilon`. In Listing 7.12 we assume `epsilon` is always larger than 0. Nevertheless, it would be appropriate to protect the `derivative` function against the occurrence of such a zero. In the main we start from \(\epsilon = 1\) and divide it iteratively by 10. At each step we compute the value of the derivative and stop the iteration when \(\epsilon \le 10^{-18}\). We expect that for smaller and smaller values of \(\epsilon\) the computed derivative is increasingly more precise. The result we obtained is listed in Table 7.1 and is somewhat surprising.

The given example is the computation of the derivative of \(\sqrt{x}\) with respect to \(x = 1\), which is equal to 0.5. It is clear from Table 7.1 that for values of \(\epsilon \ge 10^{-5}\) the derivative is not yet correct because the value of \(\epsilon\) is not yet small enough. When \(\epsilon\) takes on a value comprised between \(10^{-6}\) and \(10^{-11}\), the function always computes the correct value. For \(10^{-15} \le \epsilon < 10^{-11}\) the computed derivative moves farther and farther away form the correct value, until finally for \(\epsilon < 10^{-15}\) the result is 0! The latter effect is due to the fact that the difference between `f(x + epsilon)` and `f(x)` cancels out because of the limited precision of the numerical representation (remember that \(10^{-16} \simeq 2^{-48}\)): this is true when the derivative of the