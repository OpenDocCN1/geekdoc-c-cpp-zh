
is reduced to a point. The statement

```
a = b = c;
```

should be read as «Set b equal to c, and, in turn, a equal to b». Indeed, as mentioned before, in C a logical or mathematical expression takes on the value that is obtained when it is evaluated. The expression b = c takes on the value received by the variable b, which in turn is assigned to a. Also note that in the multiple selection structure, the alternative condition (the last one checked) is the less probable. The statements comprised between lines 12 and 26 are repeated until delta takes on a value smaller than EPSILON. To achieve a better understanding of the algorithm, we also included the line 24. It causes the solution approximation to appear on screen as the iterations progress.

## Hands on 4.3 - Solving equations

![](img/570d1241c963f2cc16893c13be889b10_138_0.png)

Use the bisection method with various approximations to solve some other equations. Start from different endpoints delimiting the interval I1 = (a, b). How does the number of necessary iterations vary as a function of the size I1 of the interval or as a function of the precision ε? What is the maximum precision possible?

There exist many equation solving algorithms. One of these is Newton's method. Let xn be an approximation of the equation solution (4.1). The successive approximation xn+1 is obtained by expanding f(x) in series up to the first order:

```
f(x_{n+1}) \simeq f(x_n) + f'(x_n)(x_{n+1} - x_n) = 0,
```

where f'(x) is the first derivative of f(x). The successive approximation is then obtained as following:

```
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}.
```

A solution is said to be found when |x_{n+1} - x_n| < ε. Newton's method converges faster than the bisection method, though the initial estimate must be rather good. If the derivative f'(x) is not known, the tangent method can be used. This method consists in approximating the derivative with the incremental ratio:

```
x_{n+1} = x_n - f(x_n) \frac{x_n - x_{n-1}}{f(x_n) - f(x_{n-1})}.
```

Try writing a program solving the same equation using different methods. Compare their performance in terms of convergence speed and dependence on the initial choice.

### 4.3.3 Searching prime numbers

Another example in which the `for` construct may be appropriate is when searching for the prime numbers between 1 and N, shown in Listing 4.9.

```c
#include <math.h>
#define N 100
main() {
    int i;
    printf("The prime numbers between 2 and %d are\n", N);
    for (i = 1; i < N; i++) {
        int j = 2, jMax = (int)sqrt(i) + 1;
        while ((j < jMax) && (i % j)) {
            j++;
        }
        if (j == jMax) {
            printf("%d\n", i);
        }
    }
}
```

Listing 4.9 Use of the `for` construct to search for prime numbers.

To check whether a number is prime we need to make sure it can only be divided by 1 and itself. The code performing this check must be repeated N times which is why the `for` construct is used (line 8). For each of the numbers i we need to check whether it can be divided by any of the numbers j between 2 and the integer larger than, but closest to its square root jMax (it is useless to try to divide by numbers larger than this one). With the `%` operator we compute the remainder for each potential divisor j. If the remainder is zero, the expression controlling the `while` on line 10 is altogether false. In this case j divides i. Therefore, the latter is not prime, and we may quit the internal cycle. The number i is prime only if the internal cycle did not end because the remainder of the division by any j was zero, but because j is equal to jMax.

Again, note that we defined some variables inside a smaller environment within the program. Also, a cycle may be present within another cycle (the internal cycles are said to be *nested*).

## Hands on 4.4 - The average of a distribution

![](img/570d1241c963f2cc16893c13be889b10_140_0.png)

A biologist is doing a research on the length of mullets throughout the year. During each i-th period of the year, he measures $N_i$ mullets, and subsequently calculates the average value of the length $l_i$, its variance $\sigma_i^2$ and the error on the average $\sigma_i^l = \sigma_i / \sqrt{N_i}$. Write a program computing these quantities, given the measures $l_i$. The biologist should first give the number of measurements he made during each period and then, one by one, the lengths of the mullets. Remember that if $\langle X \rangle$ indicates the average value of X, its variance is $\sigma^2 = \langle X^2 \rangle - \langle X \rangle^2$.

## 4.4 Deprecated statements

We already alluded to the fact that inside a C program there exist unfortunate statements related to the rules of structured programming. We duly note that the opinions regarding these statements are not unanimous. So, probably not everyone would agree with the considerations following now. Let us therefore clarify the idea behind this section. Obviously, any available construct of a programming language may be used when writing programs. Nevertheless, some constructs can be completely substituted by others that are universally accepted to be legitimate (in structured programming). Adopting solely the latter constructs guarantees that everyone will consider the programs good programming examples.

We already mentioned the break statement, whose legitimacy is subject of a (heated) debate. Indeed, this statement can easily be circumvented by rewriting the cycles.

Another contested statement is switch. The reason is that the switch statement demands the use of the break statement, which in turn many consider a regrettable choice. The switch construct creates a selection structure of the kind shown in Figure 4.3 (a). For example, the Listing 4.2 can be rewritten with this construct, thus allowing the user to select which type of conversion is to be performed, as shown in Listing 4.10. The expression following the switch statement must be of the integer type. In this case, the value of option determines which block defined by the label case will be executed. Namely, the one having the same value as the expression. At the end of each block, a break statement must be included to bring the program execution to the end of the `switch` construct, i.e., after the last curly bracket. The `default` label is reached when the value of the expression following `switch` does not coincide with any of the values of the other labels. It is easy to understand that the use of this statement does not simplify a programmer's job (the corresponding statement `if` is just as simple) and is less versatile (the control expression must be of the integer type and its value must be equal to one of the labels). For this reason we can easily live without it. On the other hand, the fact that all possible cases can immediately be identified is the reason why many programmers use the `switch` statement. At least, this is true if the program is written in an orderly way (using the indent of the statements and writing the possible cases in increasing order, placing the `default` case at the end).

```
switch (option) {
    case 1:
        printf("S = 9 / 5. * S;\n");
        printf("Value in degrees Fahrenheit= ");
        scanf("%lf",&tIn);
        tOut = (tIn - offset) * conv;
        printf("Value in degrees Celsius= %f\n",tOut);
        break;
    case 2:
        printf("S = 9 / 5. * S;\n");
        printf("Value in degrees Celsius= ");
        scanf("%lf",&tIn);
        tOut = tIn * conv + offset;
        printf("Value in degrees Fahrenheit= %f\n",tOut);
        break;
    default:
        printf("Wrong option: %d\n", option);
        exit(-1);
}
```

Listing 4.10 Use of the switch construct.

To be complete, the last statement we discuss here is `continue`, which causes a jump to the evaluation of the control expression of the cycle that contains it.

```
int n = 1, S = 0;
while (n > 0) {
    scanf("%d", &n);
    if (n % 2) continue;
    S += n;
}
printf("%d", S);
