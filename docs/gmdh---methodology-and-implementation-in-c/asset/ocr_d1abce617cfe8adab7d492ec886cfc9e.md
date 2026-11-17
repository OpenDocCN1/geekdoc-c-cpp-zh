# Function 2.3 coeff (the coefficient is computed in function comp6())

```
void comp6()
{
    unsigned short int xx, iz;
    unsigned short int q, r;
    q = 0; r = 0;
    while (r == 0)
    {
        cl = 0;
        m1 = (unsigned short int)pow(2.0, double(c1-1));
        nl = (unsigned short int)pow(2.0, double(c1));
        nz = (unsigned short int)pow(2.0, double(c1+1)) - 1;
        cj = n1;
    ////////////////////////////////
    while (q == 0)
    {
        jj = ir[nm + cl];
        xx = tree[iter][jj];
        itr[cj] = tree[iter][jj] / 100 - 10;
        iz = tree[iter][jj] / 100;
        itr[cj+1] = xx - 100*iz - 10;
        cj = cj + 2;
        if (cj > nz
            break;
        else
            cl = cl + 1;
    }
    if (itr == 1)
    {
        return;
        iter = iter - 1;
        ci = cl + 1;
    }
}
}
```

# 2.2.4 Main program

The header section and the main program are listed in Function 2.4 main. The main functions are called: void gmdh(); //main function for computing the tree of quadratic polynomials. void comp(); // for evaluating the Ivakhnenko polynomials. void comp6(); // for setting up comp(). unsigned short int coeff(); //for determining coefficients.