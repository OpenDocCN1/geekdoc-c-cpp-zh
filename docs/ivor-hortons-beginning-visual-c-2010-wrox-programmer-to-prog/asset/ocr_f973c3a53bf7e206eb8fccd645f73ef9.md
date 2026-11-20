```
// Ex5_05.cpp
// Handling an array in a function as a pointer

#include <iostream>
using std::cout;
using std::endl;

double average(double* array, int count);   //Function prototype

int main(void)
{
   double values[] = { 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0 };
   cout << endl << "Average = "
        << average(values, (sizeof values)/(sizeof values[0])) << endl;
   return 0;
}

// Function to compute an average
double average(double* array, int count)
{
   double sum(0.0);                          // Accumulate total in here
   for(int i = 0; i < count; i++)
      sum += *array++;                       // Sum array elements
   return sum/count;                         // Return average
}
```

The output is exactly the same as in the previous example.

# How It Works

As you can see, the program needed very few changes to make it work with the array as a pointer. The prototype and the function header have been changed, although neither change is absolutely necessary. If you change both back to the original version, with the first parameter specified as a double array, and leave the function body written in terms of a pointer, it works just as well. The most interesting aspect of this version is the body of the for loop statement:

```
sum += *array++;       // Sum array elements
```

Here, you apparently break the rule about not being able to modify an address specified as an array name because you are incrementing the address stored in array. In fact, you aren't breaking the rule at all. Remember that the pass-by-value mechanism makes a copy of the original array address and passes that to the function, so you are just modifying the copy here — the original array address is quite unaffected. As a result, whenever you pass a one-dimensional array to a function, you are free to treat the value passed as a pointer in every sense, and change the address in any way that you want.