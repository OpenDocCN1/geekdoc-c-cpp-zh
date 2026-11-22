| Call to Evaluate | Output Produced |
| :--- | :--- |
| `evaluate(sqrt, 0.25, 25.0, 100.0);` | `f(0.25000) = 0.500000`<br>`f(25.00000) = 5.000000`<br>`f(100.00000) = 10.000000` |
| `evaluate(sin, 0.0, 3.14159, 0.5 * 3.14159);` | `f(0.00000) = 0.000000`<br>`f(3.14159) = 0.000000`<br>`f(1.57079) = 1.000000` |

```
/*
 * Evaluate a function at three points, displaying results.
 */
void evaluate(double f(double f_arg), double pt1, double pt2, double pt3)
{
    printf("f(%5.5f) = %5.5f\n", pt1, f(pt1));
    printf("f(%5.5f) = %5.5f\n", pt2, f(pt2));
    printf("f(%5.5f) = %5.5f\n", pt3, f(pt3));
}
```

# CASE STUDY Bisection Method for Finding Roots

# PROBLEM

Develop a function `bisect` that approximates a root of a function `f` on an interval that contains an odd number of roots.

# ANALYSIS

A program that is to call function `bisect` should first tabulate function values to find an appropriate interval in which to search for a root. If a change of sign occurs on an interval, that interval must contain an odd number of roots. Figure 5.17 shows two such intervals. If there is no change of sign, the interval may contain no roots.
Let us assume that `[x_l, x_r]` (`x_left` to `x_right`) is an interval on which a change of sign does occur and in which there is exactly one root. Furthermore,