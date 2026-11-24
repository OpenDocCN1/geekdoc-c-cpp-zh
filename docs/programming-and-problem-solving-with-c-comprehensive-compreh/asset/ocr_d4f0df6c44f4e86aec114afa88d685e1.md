```
int Power(int number, // Base number
   int n) // Power to raise base to
// This function calculates and returns number to the
// nth power
// Pre: n must be greater than or equal to 0
{
   int result = 1; // Holds intermediate powers of x
   while (n > 0)
   {
      result = result * number;
      n--;
   }
   return result;
}
```

The first thing to note is that the function definition looks like a void function, except for the fact that the heading begins with the data type **int** instead of the word **void**. The second thing to observe is the Return statement at the end, which includes an integer expression between the word **return** and the semicolon.

A value-returning function returns one value—not through a parameter, but rather by means of a Return statement. The data type at the beginning of the heading declares the type of value that the function returns. This data type is called the **function type**, although a more precise term is **function value type** (or **function return type** or **function result type**).

> **Function value type** The data type of the result value returned by a function.

![](bbox=[0.156, 0.645, 0.846, 0.79])

FIGURE 9.3 Returning a Function Value to the Expression That Called the Function

The program shown in **FIGURE 9.3** invokes function **Power**. The last statement in the **Power** function returns the result as the function value.