```
f2(ext_a);
printf("ext_a = %d after the return from f2\n", ext_a);
ext_a*=ext_a;
printf("ext_a = %d \n", ext_a);
f3();
printf("ext_a = %d after return from f3\n", ext_a);
}
int f1(int x)
{
    ext_a=10;
    return ext_a;
}
void f2(int x)
{
    ext_a+=20;
}
void f3()
{
    ext_a/=100;
}
```

```
Result of the program
ext_a = 10 in the main function
ext_a = 0 after the return from f1
ext_a = 20 after the return from f2
ext_a = 400
ext_a = 4 after return from f3
```

How does the program work?

ext_a is declared as an external variable with value 10 before main(). Therefore, ext_a will be recognized all through the program.

f1, f2 & f3 are functions.

f1 returns an integer and f2 returns void, i.e., it does not return a value.

f3 neither receives nor returns any value.

In the first printf, we get ext_a=10.

Now f1 is called. In f1 ext_a=10 is passed as an argument.

The value of ext_a is 0 now in function f1. The second printf in main prints ext_a = 0

Now f2 is called.

ext_a becomes 20 now. It does not return any value. However, the third printf prints the value as 20. How does this happen? It is because the current value of ext_a is known to main function even without f2 passing it.

We discussed that a function can return only one value. However, by using a global variable, we can overcome this limitation as we have done here.

Then we square ext_a, i.e., ext_a = 400 now.