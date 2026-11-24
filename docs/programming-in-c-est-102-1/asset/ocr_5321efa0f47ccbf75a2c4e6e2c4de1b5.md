# OUTPUT

```
Enter an integer number: 2345
Sum of last two digits is = 9
```

Program 11: Write a function namely myFact in C to find the factorial of a given number. Also, write another function in C namely nCr which accepts two positive integer parameters n and r and returns the value of the mathematical function C(n,r) ( n! / ( r! x (n - r)! ) ). The function nCr is expected to make use of the factorial function myFact.

```
#include <stdio.h>
double myFact(int);
double ncr(int, int);
int main(){
    int n, r;
    double ncr1, npr1;
    printf("Enter the value of n and r\n");
    scanf("%d%d",&n,&r);
    ncr1 = ncr(n, r);
    printf("%dC%d = %.1f\n", n, r, ncr1);
    return 0;
}
double ncr(int n, int r) {
    double result;
    result = myFact(n)/(myFact(r)*myFact(n-r));
    return result;
}
double myFact(int n) {
    int c;
    double result = 1;
    for (c = 1; c <= n; c++)
    result = result*c;
    return result;
}
```

# OUTPUT

```
Enter the value of n and r
```