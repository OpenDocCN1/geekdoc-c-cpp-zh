Program 12: Write a function namely myFact in C to find the factorial of a given number. Also, write another function in C namely nCr and nPr which accepts two positive integer parameters n and r and returns the value of the mathematical function P(n,r)!/(n-r)! and C(n,r) ( n! / ( r! x (n - r)! ) ). The function nCr and nPr are expected to make use of the factorial myFact.

```
#include <stdio.h>
double myFact(int);
double ncr(int, int);
double npr(int, int);
int main(){
int n, r;
double ncr1, npr1;
printf("Enter the value of n and r\n");
scanf("%d%d",&n,&r);
ncr1 = ncr(n, r);
npr1 = npr(n, r);
printf("%d%d%cd = %.1f\n", n, r, ncr1);
printf("%d%d%cd = %.1f\n", n, r, npr1);
return 0;
}
double ncr(int n, int r) {
double result;
result = myFact(n)/(myFact(r)*myFact(n-r));
return result;
}
double npr(int n, int r) {
double result;
result = myFact(n)/myFact(n-r);
return result;
}
double myFact(int n) {
```