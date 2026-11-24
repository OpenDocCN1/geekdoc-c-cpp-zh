```
printf("result=%ld", result);
```

```
long int fact(int n)
{
 if (n<0) return 0;
 else
 if ((n==1)||(n==0)) return 1;
 else
 return (n*fact(n-1));
}
```

**Result of program**
Enter the number whose factorial is to be found
10
result=3628800

Now let us analyze how the program proceeds. We get an integer n from the keyboard. In order to find factorial n, we call fact(n), where fact is the function for finding the factorial of number n. The recursion takes place in function fact. Assume that n=1. The main function calls fact(1), which will be assigned to result in the main function after return from the function. In the function since n is equal to 1, 1 is returned and printed in main().

Next, assume we want to find out the factorial of say, 2 and fact(2) is called. In the function fact, since n is not equal to 1, n * fact(n-1) is returned, i.e., 2 * fact(1) is returned to result. Result = 2 * fact(1). This intermediate result is stored somewhere, and can be called stack. Stack is an array which stores values and gives the last element first. The writing into stack is popularly called push and getting information from stack is called pop. We have not defined any stack, and therefore we can assume that the system does this for us. After pushing the intermediate result into stack, the program calls fact(1), which returns 1. Now the intermediate result is popped and the value of fact 1 is substituted to get the factorial of 2 as 2.

Let us now call factorial 5. We call fact and get back
result = 5 * fact(4)
- [1]
Now fact(4) is called to get 4 * fact(3). Substituting this in [1], we get
result = 5 * 4 * fact(3).

fact(3) again is called to get 3 * fact(2) and so on, till we get fact(1) which will be returned as 1. Therefore, we get factorial 5 as 5 x 4 x 3 x 2 x 1. Such repetitive calling of the same function is called recursion. The calls are recursive. The result and function fact has been declared to be of type long so as to take care of large numbers. If the fact function were not called repeatedly, the program size would have become very large. Thus, recursion keeps the program size small, but understanding recursion is not easy. If the program can be visualized as recursive, it will result in compact code. Recursive functions can easily become infinite loops. Therefore the functions should have a statement with if so that the program will definitely terminate. In the factorial program, assume for a moment that the first statement in fact function is absent. Then we have to end the program only when n becomes 1. What will happen, if by chance n is entered as a negative number? The program will get into an endless loop. Therefore to avoid such eventualities we can either have a statement as follows: