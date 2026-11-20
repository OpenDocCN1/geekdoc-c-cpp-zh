
Sample Run: In this sample run, the user input is shaded.
Enter a number in decimal: 57
Decimal 57 = 111001 binary

## QUICK REVIEW

- 1. The process of solving a problem by reducing it to smaller versions of itself is called recursion.
- 2. A recursive definition defines a problem in terms of smaller versions of itself.
- 3. Every recursive definition has one or more base cases.
- 4. A recursive algorithm solves a problem by reducing it to smaller versions of itself.
- 5. Every recursive algorithm has one or more base cases.
- 6. The solution to the problem in a base case is obtained directly.
- 7. A function is called recursive if it calls itself.
- 8. Recursive algorithms are implemented using recursive functions.
- 9. Every recursive function must have one or more base cases.
- 10. The general solution breaks the problem into smaller versions of itself.
- 11. The general case must eventually be reduced to a base case.
- 12. The base case stops the recursion.
- 13. While tracing a recursive function:
  - Logically, you can think of a recursive function as having an unlimited number of copies of itself.
  - Every call to a recursive function—that is, every recursive call—has its own code and its own set of parameters and local variables.
  - After completing a particular recursive call, control goes back to the calling environment, which is the previous call. The current (recursive) call must execute completely before control goes back to the previous call. The execution in the previous call begins from the point immediately following the recursive call.
- 14. A function is called directly recursive if it calls itself.
- 15. A function that calls another function and eventually results in the original function call is said to be indirectly recursive.
- 16. A recursive function in which the last statement executed is the recursive call is called a tail recursive function.
- 17. To design a recursive function, you must do the following:
  - a. Understand the problem requirements.
  - b. Determine the limiting conditions. For example, for a list, the limiting condition is the number of elements in the list.

## EXERCISES

The number in parentheses at the end of an exercise refers to the learning objective listed at the beginning of the chapter.

- 1. Mark the following statements as true or false.
  - a. A recursive solution of a problem reduces the problem into smaller versions of itself. (1)
  - b. Every recursive definition must have one or more base cases. (2)
  - c. The general case stops the recursion. (2, 3)
  - d. In the general case, the solution to the problem is obtained directly. (2, 3)
  - e. It is not necessary for a recursive function to have a base case because the general case provides the solution. (2, 4)
  - f. A recursive function always returns a value. (4)
  - g. Every call to a recursive function has its own code and its own set of parameters and local variables. (4)
  - h. A function that calls itself is called directly recursive. (5)
- 2. What is a base case? (2)
- 3. What is a recursive case? (2)
- 4. What is direct recursion? (5)
- 5. What is indirect recursion? (5)
- 6. What is tail recursion? (1, 5)
- 7. Consider the following recursive function: (2, 3, 4, 6)

```
int mystery(int number)    //Line 1
{
   if (number == 0)        //Line 2
      return 0;            //Line 3
   else                    //Line 4
      return(mystery(number + 1) - number); //Line 5
}
```

  - a. Identify the base case.
  - b. Identify the general case.
  - c. What valid values can be passed as parameters to the function mystery?
  - d. If mystery(0) is a valid call, what is its value? If not, explain why.
  - e. If mystery(10) is a valid call, what is its value? If not, explain why.
  - f. If mystery(-3) is a valid call, what is its value? If not, explain why.

- 8. Consider the following recursive function: (2, 3, 4, 6)

```
void funcRec(int u, char v) //Line 1
{
if (u == 0) //Line 2
cout << v; //Line 3
else //Line 4
{ //Line 5
char w; //Line 6
w = static_cast<char> //Line 7
(static_cast<int>(v) + 1); //Line 8
funcRec(u - 1, w); //Line 9
} //Line 10
}
```

Answer the following questions:

  - a. Identify the base case.
  - b. Identify the general case.
  - c. What is the output of the following statement?
    `funcRec(5, 'A');`

- 9. Consider the following recursive function:

```
void recFun(int x)
{
if (x > 0)
{ cout << x % 10 << " ";
recFun(x / 10);
}
else if (x == 0)
cout << x << endl;
}
```

What is the output of the following statements? (4, 6)

  - a. recFun(258); b. recFun(7); c. recFun(36); d. recFun(-85);

- 10. Consider the following recursive function:

```
void recFun(int u)
{
if (u == 0)
cout << "Zero! ";
else
{ cout << "Negative ";
recFun(u + 1);
}
}
```

What is the output, if any, of the following statements? (4, 6)

  - a. recFun(8); b. recFun(0); c. recFun(-2);

- 11. Consider the following recursive function:

```
void exercise(int x)
{
    if (x > 0 && x < 10)
    {
        cout << x << " ";
        exercise(x + 1);
    }
}
```

What is the output of the following statements? (4, 6)

  - a. exercise(); b. exercise(5); c. exercise(10); d. exercise(-5);

- 12. Consider the following function:

```
int test(int x, int y)
{
    if (x <= y)
        return y - x;
    else
        return test(x - 1, y + 1);
}
```

What is the output of the following statements? (4, 6)

  - a. cout << test(3, 100) << endl;
  - b. cout << test(15, 7) << endl;

- 13. Consider the following function:

```
int func(int x)
{
    if (x == 0)
        return 2;
    else if (x == 1)
        return 3;
    else
        return (func(x - 1) + func(x - 2));
}
```

What is the output of the following statements? (4, 6)

  - a. cout << func(0) << endl;
  - b. cout << func(1) << endl;
  - c. cout << func(2) << endl;
  - d. cout << func(5) << endl;

- 14. Consider the following recursive function:

```
void recFun(int x, int y)
{
    if (x > 0 && y > 0)
    {
if (x >= y && y != 0)
{
    cout << x % y << " ";
    recFun(x - y, y);
}
else if (y > x && x != 0)
{
    cout << y % x << " ";
    recFun(y - x, x);
}
else
    cout << x + y << endl;
}
}
```

What is the output of the following statements? (4, 6)

  - a. recFun(180, 38); b. recFun(75, 26); c. recFun(13, 86);
  - d. recFun(56, 148);

- 15. Consider the following function:

```
int test(int x, int y)
{
    if (abs(x - y) <= 1)
        return x + y;
    else if (x > y)
        return test(x - 1, y + 1);
    else if (y > x)
        return test(x + 1, y - 1);
}
```

What is the output of the following statements? (4, 6)

  - a. cout << test(8, 2) << endl;
  - b. cout << test(5, 16) << endl;
  - c. cout << test(-25, 2) << endl;
  - d. cout << test(8, -6) << endl;
  - e. cout << test(-20, -36) << endl;

- 16. Suppose that intArray is an array of integers, and length specifies the number of elements in intArray. Also, suppose that low and high are two integers such that 0 <= low < length, 0 <= high < length, and low < high. That is, low and high are two indices in intArray. Write a recursive definition that reverses the elements in intArray between low and high. (2, 3, 4, 6)

- 17. Write a recursive algorithm to multiply two positive integers m and n using repeated addition. Specify the base case and the general case. (2, 3, 4, 6)

- 18. Consider the following problem: How many ways can a committee of four people be selected from a group of 10 people? There are many other similar problems in which you are asked to find the number of ways to select a set of items from a given set of items. The general problem can be stated as follows: Find the number of ways r different things can be chosen from a set of n items, in which the r and n are nonnegative integers and r <= n. Suppose C(n, r) denotes the number of ways r different things can be chosen from a set of n items. Then, C(n,r) = \frac{n!}{r!(n-r)!} in which the exclamation point denotes the factorial function. Moreover, C(n, 0) = C(n, n) = 1. It is also known that C(n, r) = C(n - 1, r - 1) + C(n - 1, r). (2, 3, 4, 6)

  - a. Write a recursive algorithm to determine C(n, r). Identify the base case(s) and the general case(s).
  - b. Using your recursive algorithm, determine C(5, 3) and C(9, 4).

## PROGRAMMING EXERCISES

- 1. Write a recursive function that takes as parameter a nonnegative integer and generates the following pattern of stars. If the nonnegative integer is 4, then the pattern generated is:

```
****
***
**
*
*
**
***
****
*****
```

Also, write a program that prompts the user to enter the number of lines in the pattern and uses the recursive function to generate the pattern. For example, specifying 4 as the number of lines generates the above pattern.

- 2. Write a recursive function to generate the following pattern of stars:

```
*
* *
* * *
* * * *
* * * * *
* * * *
* * *
* *
*
```

Also, write a program that prompts the user to enter the number of lines in the pattern and uses the recursive function to generate the pattern. For example, specifying 4 as the number of lines generates the above pattern.
