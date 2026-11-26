Instead, others do depend on it, because the boundary effects become more important as the dimensions of the space where the spins are embedded increase.

We end this section with a final advice on how to measure the interesting quantities, such as the magnetization and the energy in the Ising model, during the Monte Carlo evolution. The most obvious solution is to write a function that computes everything we are interested in, starting from the system configuration. However, if we want to measure frequently (eventually after each MCS), it would be much more convenient to keep variables with the updated value of the interesting quantities. To this purpose, we can easily change the function performing a MCS for the Ising model. Indeed, we just need to add a few lines of code in the points where the value of the spin s[site] is inverted,

```
if (sum <= 0 || FRANDOM < prob[sum]) {
    s[site] = -s[site];
    *pMag += 2 * s[site];
    *pEner += 2 * sum;
}
```

where pMag and pEner (passed to the function) are pointers to the variables containing, respectively, the quantities M(s) and E(s), which are always up-to-date in this way. To implement this strategy without making any errors it is strictly necessary to use variables of the integer type. This is because, as explained in Section 4.5, when summing many floating-point variables, we may commit a very large rounding error (and, in order to have an optimized code, it is not wise to use the Kahan algorithm inside the program main function). In the case it is impossible to express the desired quantities in terms of integer variables, we suggest to recompute them each time they are needed, rather them keeping them up-to-date.