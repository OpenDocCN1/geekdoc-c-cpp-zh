```
*val = -(*val);
}
```

**9.11** Complete the following program skeleton. When finished, the program will ask the user for a length (in inches), convert that value to centimeters, and display the result. You are to write the function convert. (Note: 1 inch = 2.54 cm. Do not modify function main.)

```
#include <iostream>
#include <iomanip>
using namespace std;

// Write your function prototype here.

int main()
{
   double measurement;

   cout << "Enter a length in inches, and I will convert\\n";
   cout << " it to centimeters: ";
   cin >> measurement;

   convert(&measurement);

   cout << fixed << setprecision(4);
   cout << "Value in centimeters: " << measurement << endl;

   return 0;
}

//
// Write the function convert here.
//
```

**9.12** Look at the following array definition:

```
const int numbers[SIZE] = { 18, 17, 12, 14 };
```

Suppose we want to pass the array to the function processArray in the following manner:

```
processArray(numbers, SIZE);
```

Which of the following function headers is the correct one for the processArray function?

+   A) void processArray(const int *arr, int size)
+   B) void processArray(int * const arr, int size)

**9.13** Assume ip is a pointer to an int. Write a statement that will dynamically allocate an integer variable and store its address in ip. Write a statement that will free the memory allocated in the statement you wrote above.

**9.14** Assume ip is a pointer to an int. Then, write a statement that will dynamically allocate an array of 500 integers and store its address in ip. Write a statement that will free the memory allocated in the statement you just wrote.

**9.15** What is a null pointer?

**9.16** Give an example of a function that correctly returns a pointer.

**9.17** Give an example of a function that incorrectly returns a pointer.