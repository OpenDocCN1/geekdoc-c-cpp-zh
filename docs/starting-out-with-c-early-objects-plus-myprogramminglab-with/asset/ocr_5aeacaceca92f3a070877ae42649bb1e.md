However, we could have eliminated the result variable entirely and returned the expression num1 + num2, as shown in the following code:

```
int sum(int num1, int num2)
{
    return num1 + num2;
}
```

The prototype for a value-returning function follows the same conventions that we covered earlier. Here is the prototype for the sum function:

```
int sum(int num1, int num2);
```

# Calling a Value-Returning Function

Program 6-11 shows an example of how to call the sum function.

# Program 6-11

```
// This program uses a function that returns a value.
#include <iostream>
using namespace std;

// Function prototype
int sum(int num1, int num2);

int main()
{
   int value1 = 20,    // The first value
       value2 = 40,    // The second value
       total;          // Holds the returned total

   // Call the sum function, passing the contents of
   // value1 and value2 as arguments. Assign the return
   // value to the total variable.
   total = sum(value1, value2);

   // Display the sum of the values
   cout << "The sum of " << value1 << " and "
        << value2 << " is " << total << endl;
   return 0;
}

/************************************************************
 *                      sum                                 *
 * This function returns the sum of its two parameters.     *
 ************************************************************/
int sum(int num1, int num2)
{
   return num1 + num2;
}
```

# Program Output

The sum of 20 and 40 is 60