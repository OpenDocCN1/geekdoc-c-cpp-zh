```
14. #include <iostream>
#include <string>
using namespace std;
void function(string, int, int);
int main()
{
    string mystr = "Hello";
    cout << mystr << endl;
    function(mystr, 0, mystr.size()));
    return 0;
}
void function(string str, int pos, int size)
{
    if (pos < size)
    {
        function(str, pos + 1, size);
        cout << str[pos];
    }
}
```

# Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

+   1. Iterative Factorial
+   Write an iterative version (using a loop instead of recursion) of the factorial function shown in this chapter. Test it with a driver program.

+   2. Recursive Conversion
+   Convert the following function to one that uses recursion.
+   void sign(int n)
+   {
+       while (n > 0)
+       cout << "No Parking\n";
+       n--;
+   }
+   Demonstrate the function with a driver program.

+   3. QuickSort Template
+   Create a template version of the QuickSort algorithm that will work with any data type. Demonstrate the template with a driver function.

+   4. Recursive Array Sum
+   Write a function that accepts an array of integers and a number indicating the number of elements as arguments. The function should recursively calculate the sum of all the numbers in the array. Demonstrate the function in a driver program.

+   5. Recursive Multiplication
+   Write a recursive function that accepts two arguments into the parameters x and y. The function should return the value of x times y. Remember, multiplication can be performed as repeated addition:
+   7 * 4 = 4 + 4 + 4 + 4 + 4 + 4 + 4