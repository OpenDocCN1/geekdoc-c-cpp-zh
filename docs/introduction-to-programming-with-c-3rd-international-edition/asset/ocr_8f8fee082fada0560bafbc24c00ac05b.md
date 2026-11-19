# 6.1 Introduction

Key Point Functions can be used to define reusable code and organize and simplify code.

Suppose that you need to find the sum of integers from 1 to 10, from 20 to 37, and from 35 to 49, respectively. You may write the code as follows:

```
int sum = 0;
for (int i = 1; i <= 10; i++)
    sum += i;
cout << "Sum from 1 to 10 is " << sum << endl;

sum = 0;
for (int i = 20; i <= 37; i++)
    sum += i;
cout << "Sum from 20 to 37 is " << sum << endl;

sum = 0;
for (int i = 35; i <= 49; i++)
    sum += i;
cout << "Sum from 35 to 49 is " << sum << endl;
```

You may have observed that computing these sums from 1 to 10, from 20 to 37, and from 35 to 49 are very similar except that the starting and ending integers are different. Wouldn't it be nice if we could write the common code once and reuse it? We can do so by defining a function and invoking it.

The preceding code can be simplified as follows:

```
int sum(int i1, int i2)
{
    int sum = 0;
    for (int i = i1; i <= i2; i++)
        sum += i;
    return sum;
}

int main()
{
    cout << "Sum from 1 to 10 is " << sum(1, 10) << endl;
    cout << "Sum from 20 to 37 is " << sum(20, 37) << endl;
    cout << "Sum from 35 to 49 is " << sum(35, 49) << endl;

    return 0;
}
```

Lines 1–8 defines the function named sum with two parameters i1 and i2. The statements in the main function invokes sum(1, 10) to compute sum from 1 to 10, and sum(20, 37) to compute sum from 20 to 37, and sum(35, 49) to compute sum from 35 to 49.

A function is a collection of statements grouped together to perform an operation. In earlier chapters, you learned about such functions as pow(a, b), rand(), srand(seed), time(0), and main(). When you call the pow(a, b) function, for example, the system actually executes the statements in the function and returns the result. In this chapter, you will learn how to define and use functions and apply function abstraction to solve complex problems.