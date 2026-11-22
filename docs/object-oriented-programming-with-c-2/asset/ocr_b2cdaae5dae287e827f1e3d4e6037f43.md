```
{
   for(i = 1; i <= n; i++)
      f *= i;
   }
return(f);
}
```

```
**Input-Output:**
**First Run:**
Enter a number
-4
The number entered is -ve (The control goes to the operating system)

**Second Run:**
Enter a number
5
Factorial = 120   (The control is transferred to the main())
```

# Explanation

In Program 7.7, if the number passed to the function `fact()` is negative, the entire program is terminated because the statement `exit(0);` gets executed and the control is transferred to the operating system. But if a positive integer is passed to the function `fact()`, its factorial is found out and the return statement in the function `fact()` on its execution returns the factorial value to the calling function (`main()`).

# 7.10 Recursion

Suppose `f1()`, `f2()` and `f3()` are three functions. The function `f1()` can call `f2()`, in turn, `f2()` can call `f3()`. Likewise, nesting of the function calls can be to any level depending on the requirement. There is one more possibility with regard to functions, which needs to be mentioned. That is, a function `f()` can call itself `f()`. The phenomenon of a function calling itself is called recursion. The function involved in the process is referred to as a **recursive function**.

There are a number of problems, the solutions of which can be expressed in terms of recursive steps. A solution to a problem is said to be expressible in terms of recursive steps if it can be expressed in terms of its subsolutions. These can be implemented by the use of recursive functions. When a recursive function is employed to solve these problems, care needs to be taken to see to it that the function does not call itself again at some point of time by which the solution for the problem has been arrived at. This is accomplished with the help of a **terminating condition**.

# Problem 1 Finding the factorial of a number 4.

**Solution:** Mathematically, factorial of 4 is denoted by 4!.

4! = 4 * 3!
   = 4 * 3 * 2!
   = 4 * 3 * 2 * 1!
   = 4 * 3 * 2 * 1
   = 24