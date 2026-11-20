```
for(int i {}; i < count; i++)
    sum += array[i];       // Sum array elements
}
    return sum/count;      // Return average
}
```

The program produces the following output:

Average = 5.5

# How It Works

The average() function is designed to work with an array of any length. As you can see from the prototype, it accepts two arguments: the array and a count of the number of elements. The function is called in main() in this statement:

```
cout << endl << "Average = " << average(values, _countof(values)) << endl;
```

The function is called with the first argument as the array name, values, and the second argument as an expression that evaluates to the number of elements in the array.

The number of elements is produced by the _countof() macro. Note that you cannot apply this macro to an array parameter in a function because only the address of the array is known.

Within the body of the function, the computation is expressed the way you would expect. There's no significant difference between this and the way you would write the computation if you implemented it directly in main().

The output confirms that everything works as we anticipated.

# TRY IT OUT Using Pointer Notation When Passing Arrays

You haven't exhausted all the possibilities here. As you determined at the outset, the array name is passed as a pointer — to be precise, as a copy of a pointer — so within the function, you are not obliged to work with the data as an array at all. You could modify the function in the example to work with pointer notation throughout, in spite of the fact that you are using an array.

```
// Ex5_05.cpp
// Handling an array in a function as a pointer
#include <iostream>
using std::cout;
using std::endl;
double average(double* array, int count);   //Function prototype
int main()
{
   double values[] { 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0 };
   cout << endl << "Average = "
```