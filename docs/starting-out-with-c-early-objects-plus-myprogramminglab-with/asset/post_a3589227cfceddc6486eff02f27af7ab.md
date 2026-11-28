
How can we write a program for producing proof sequences for a pair of words? One idea is to start with the first word as the current word. Then, swap an adjacent pair of letters to obtain a new current word. Repeating this strategy will generate a sequence of words. If the current word ever turns out to be the target word, we know we have a proof sequence.

Although the approach we have just outlined is easy to think of, it is difficult to implement. An alternative approach involves sorting. If a transformation between the two words is possible, sorting them will yield the same word. If in addition, we use a sorting method that works by swapping adjacent letters, the sorting process will yield a proof sequence from each of the original words to the same word. For example, sorting tops and spot yields the same word opst with the corresponding sequences

tops, otps, opts, opst

and

spot, psot, post, opst.

Notice that the second sequence is a sequence from opst to spot in reverse. By concatenating this last sequence to the first and eliminating the duplicate entry in the middle, we obtain the proof sequence from tops to spot:

tops, otps, opts, spot, spot, psot, post, spot

Let us consider some details related to the implementation of this plan. Rather than keep a list of intermediate words generated during the sort, we can keep a list of swaps or transpositions performed by the sort. We do this by storing the index i for each pair (i, i+1) of positions of characters swapped by the transposition. Our program uses the well known Bubblesort sorting algorithm. A function

```
sort(char str[], int size, vector<int>& transpose)
```

is used to sort an array of characters of a given size while saving the list of transpositions performed on the array during the sort. Once both words have been sorted, the resulting two lists of transpositions will be applied to a copy of the first word as previously described, and the words resulting from the application of each transposition will be printed. This strategy is implemented in the following program.

## Program 16-19

```cpp
// This program solves the word transformation puzzle.
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>
using namespace std;
// Prototype
void sort(char str[], int size, vector<int>& transpositions);
int main()
{
 // The two words and a copy of the first word
 char str1[] = "spot";
 char str1Copy[] = "spot";
 char str2[] = "stop";

 // These vectors hold the list of transpositions
 vector<int> transpose;
 vector<int> reverse_transpose;

 // Sort the two words
 cout << "The first word is " << str1 << endl
 << "The second word is " << str2 << endl;
 sort(str1, 4, transpose);
 sort(str2, 4, reverse_transpose);

 // Apply the first list of transpositions
 cout << "The transformation steps are: " << endl;
 cout << str1Copy << " ";
 for (int k = 0; k < transpose.size(); k++)
 {
 int index = transpose[k];
 swap(str1Copy[index], str1Copy[index + 1]);
 cout << str1Copy << " ";
 }
 // Apply the second list of transpositions
 // in reverse order
 for (int k = reverse_transpose.size()-1; k >=0; k--)
 {
 int index = reverse_transpose[k];
 swap(str1Copy[index], str1Copy[index + 1]);
 cout << str1Copy << " ";
 }
 cout << endl;
 return 0;
}
/**********************************************************************
 * This is a version of Bubblesort that saves a list of all *
 * transpositions that are needed to sort the list *
 ************************************************************************/
 void sort(char str[], int size, vector<int>& transpositions)
{
 // Last index of portion yet to be sorted
 int upperBound = size-1;
 while (upperBound > 0)
{
 for (int k = 0; k < upperBound; k++ )
{
 if (str[k] > str[k+1])
{
 // Save the swap index
 transpositions.push_back(k);
 swap(str[k], str[k+1]);
 }
 }
 }
 upperBound--;
 }
}
```

```
Program Output
The first word is spot
The second word is stop
The transformation steps are:
spot pst post opst ospt sopt sopt stop
```

## Review Questions and Exercises

### Fill-in-the-Blank

- 1. The line containing a throw statement is known as the ______.
- 2. The ______ block should enclose code that directly or indirectly might cause an exception to be thrown.
- 3. The ______ block handles an exception.
- 4. When writing function or class templates, you use a(n) ______ to specify a generic data type.
- 5. The beginning of a template is marked by a(n) ______.
- 6. When declaring objects of class templates, the ______ you wish to pass into the type parameter must be specified.
- 7. A(n) ______ container organizes data in a sequential fashion similar to an array.
- 8. A(n) ______ container uses keys to rapidly access elements.
- 9. ______ are pointer-like objects used to access information stored in a container.

### C++ Language Elements

- 10. Modify the simpleVector template presented in this chapter to include an overloaded assignment operator.

### Algorithm Workbench

- 11. Write a function template that takes a generic array of a given size as a parameter and reverses the order of the elements in the array. The first parameter of the function should be the array, the second parameter should be the size of the array.
- 12. Write a function template that is capable of adding any two numeric values and returning the result.

13. Describe what will happen if you call the function of question 11 and pass it an array of char.

14. Describe what will happen if you call the function of question 11 and pass it an array of string.

### Find the Error

15. Each of the following declarations or code segments has errors. Locate as many as possible.

```
A) catch
{
    quotient = divide(num1, num2);
    cout << "The quotient is " << quotient << endl;
}
try (string exceptionString)
{
    cout << exceptionString;
}
}
```

```
B) try
{
    quotient = divide(num1, num2);
}
cout << "The quotient is " << quotient << endl;
catch (string exceptionString)
{
    cout << exceptionString;
}
}
```

```
C) template <class T>
T square(T number)
{
    return T * T;
}
}
```

```
D) template <class T>
int square(int number)
{
    return number * number;
}
}
```

```
E) template <class T1, class T2>
T1 sum(T1 x, T1 y)
{
    return x + y;
}
}
```

F) Assume the following declaration appears in a program that uses the SimpleVector class template presented in this chapter.
SimpleVector<int> array(25);

G) Assume the following statement appears in a program that has defined valueSet as an object of the SimpleVector class presented in this chapter. Assume that valueSet is a vector of ints, and has 20 elements.
cout << valueSet<int>[2] << endl;

### Soft Skills

16. Suppose that you are part of a project team and it becomes clear to you that one of the team members is not “pulling his weight.” What should you do if you are the project leader? What should you do if you are not the project leader?

## Programming Challenges

### 1. String Bound Exceptions

Write a class `BCheckString` that is derived from the STL `string` class. This new class will have two member functions:

- A) A `BCheckString(string s)` constructor that receives a string object passed by value and passes it on to the base class constructor.

- B) A `char operator[] (int k)` function that throws a `BoundsException` object if `k` is negative or is greater than or equal to the length of the string. If `k` is within the bounds of the string, this function will return the character at position `k` in the string.

You will need to write the definition of the `BoundsException` class. Test your class with a main function that attempts to access characters that are within and outside the bounds of a suitably initialized `BCheckString` object.

### 2. Arithmetic Exceptions

Write a function that accepts an integer parameter and returns its integer square root. The function should throw an exception if it is passed an integer that is not a perfect square. Demonstrate the function with a suitable driver program.

![](img/9245f44394d422ccff065269d9e9978e_1044_0.png)

### 3. Min/Max Templates

Write templates for the two functions `min` and `max`. `min` should accept two arguments and return the value of the argument that is the lesser of the two. `max` should accept two arguments and return the value of the argument that is the greater of the two. Design a simple driver program that demonstrates the templates with various data types.

### 4. Sequence Accumulation

Write a function

```
T accum(vector<T> v)
```

that forms and returns the “sum” of all items in the vector `v` passed to it. For example, if `T` is a numeric type such as int or double, the numeric sum will be returned, and if `T` represents the STL string type, then the result of concatenation is returned.

> **NOTE:** For any type `T`, the expression `T()` yields the value or object created by the default constructor. For example, `T()` yields the empty string object if `T` is the string class. If `T` represents a numeric type such as `int`, then `T()` yields 0. Use this fact to initialize your “accumulator.”
