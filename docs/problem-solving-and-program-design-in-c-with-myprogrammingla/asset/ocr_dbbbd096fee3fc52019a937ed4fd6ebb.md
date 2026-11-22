# FIGURE 10.10 (continued)

```
{
    complex_t csum;

    csum.real = c1.real + c2.real;
    csum.imag = c1.imag + c2.imag;
    return (csum);
}

/*
 * * Returns difference c1 - c2
 * /
complex_t
subtract_complex(complex_t c1, complex_t c2) /* input parameters */
{
    complex_t cdiff;

    cdiff.real = c1.real - c2.real;
    cdiff.imag = c1.imag - c2.imag;
    return (cdiff);
}

/* ** Stub **
 * Returns product of complex values c1 and c2
 * /
complex_t
multiply_complex(complex_t c1, complex_t c2) /* input parameters */
{
    printf("Function multiply_complex returning first argument\n");
    return (c1);
}

/* ** Stub **
 * Returns quotient of complex values (c1 / c2)
 * /
complex_t
divide_complex(complex_t c1, complex_t c2) /* input parameters */
{
    printf("Function divide_complex returning first argument\n");
    return (c1);
}
```