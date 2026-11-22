# FIGURE 5.19 (continued)

```
root_found = FALSE; /* no root found yet */
while (fabs(x_right - x_left) > epsilon && !root_found)
{
    /* Computes midpoint and function value at midpoint */
    x_mid = (x_left + x_right) / 2.0;
    f_mid = f(x_mid);

    if (f_mid == 0.0) { /* Here's the root */
        root_found = TRUE;
    } else if (f_left * f_mid < 0.0) /* Root in [x_left,x_mid]*/
        x_right = x_mid;
    } else /* Root in [x_mid,x_right]*/
        x_left = x_mid;
    }

    /* Trace loop execution - print root location or new interval */
    if (root_found)
        printf("\nRoot found at x = %7.f, midpoint of [% .7f, % .7f]",
            x_mid, x_left, x_right);
    else
        printf("\nNew interval is [% .7f, % .7f]",
            x_left, x_right);
}

/* If there is a root, it is the midpoint of [x_left, x_right] */
return ((x_left + x_right) / 2.0);
}

/* Functions for which roots are sought */

/* 3 2
* 5x - 2x + 3
*/
double
g(double x)
{
    return (5 * pow(x, 3.0) - 2 * pow(x, 2.0) + 3);
}
```