
## Program 8-25 (continued)

```cpp
// Now remove another value from the vector
cout << "Popping a value from the vector...\n";
values.pop_back();
cout << "The size of values is now " << values.size() << endl;
// Remove the last value from the vector
cout << "Popping a value from the vector...\n";
values.pop_back();
cout << "The size of values is now " << values.size() << endl;
return 0;
}
```

### Program Output

The size of values is 3
Popping a value from the vector...
The size of values is now 2
Popping a value from the vector...
The size of values is now 1
Popping a value from the vector...
The size of values is now 0

> NOTE: The pop_back function is a void function that does not return the value being removed from the vector. The following line of code will *not* work:
> 
> cout << "The value being removed from the vector is "
> << values.pop_back() << endl; // Error!

## Clearing a Vector

To completely clear the contents of a vector, use the `clear` member function, as shown in the following example:

```
numbers.clear();
```

After this statement executes, numbers will be cleared of all its elements. Program 8-26 demonstrates the function.

## Program 8-26

```cpp
// This program demonstrates the vector clear member function.
#include <iostream>
#include <vector>
using namespace std;
```

## Program 8-26 (continued)

```cpp
6 int main()
7 {
8     vector<int> values(100);
9
10    cout << "The values vector has "
11        << values.size() << " elements.\n";
12    cout << "I will call the clear member function...\n";
13    values.clear();
14    cout << "Now the values vector has "
15        << values.size() << " elements.\n";
16    return 0;
17 }
```

### Program Output

The values vector has 100 elements.
I will call the clear member function...
Now the values vector has 0 elements.

## Detecting an Empty Vector

To determine if a vector is empty, use the empty member function. The function returns true if the vector is empty, and false if the vector has elements stored in it. Assuming set is a vector, here is an example of its use:

```
if (set.empty())
    cout << "No values in set.\n";
```

Program 8-27 uses a function named avgVector, which demonstrates the empty member function.

## Program 8-27

```cpp
1 // This program demonstrates the vector empty member function.
2 #include <iostream>
3 #include <vector>
4 using namespace std;
5
6 // Function prototype
7 double avgVector(vector<int>);
8
9 int main()
10 {
11     vector<int> values;     // Define a vector to hold int values
12     int numValues;          // Number of values to be averaged
13     double average;         // Average of the stored values
14
15     // Get the number of values to average
16     cout << "How many values do you wish to average? ";
17     cin >> numValues;
18
```

## Program 8-27 (continued)

```cpp
19 // Get the values and store them in a vector
20 for (int count = 0; count < numValues; count++)
21 { int tempValue;
22
23 cout << "Enter an integer value: ";
24 cin >> tempValue;
25 values.push_back(tempValue);
26 }
27 // Get the average of the values and display it
28 average = avgVector(values);
29 cout << "Average: " << average << endl;
30 return 0;
31 }
32
33 /**********************************************************************
34 * avgVector
35 * This function accepts an int vector as its argument. If
36 * the vector contains values, the function returns the
37 * average of those values. Otherwise, an error message is
38 * displayed and the function returns 0.0.
39 ************************************************************************/
40 double avgVector(vector<int> vect)
41 {
42 int total = 0; // Accumulator
43 double avg = 0.0;
44
45 if (vect.empty()) // Determine if the vector is empty
46 cout << "No values to average.\n";
47 else
48 { for (int count = 0; count < vect.size(); count++)
49 total += vect[count];
50 avg = static_cast<double>(total)/vect.size();
51 }
52 return avg;
53 }
```

### Program Output with Example Input Shown in Bold

How many values do you wish to average? **4[Enter]**
Enter an integer value: **12[Enter]**
Enter an integer value: **3[Enter]**
Enter an integer value: **7[Enter]**
Enter an integer value: **9[Enter]**
Average: 7.75

### Program Output with Different Example Input Shown in Bold

How many values do you wish to average? **0[Enter]**
No values to average.
Average: 0

## Summary of Vector Member Functions

Table 8-3 provides a summary of the vector member functions we have discussed, as well as some additional ones.

### Table 8-3 Vector Member Functions

| Member Function | Description |
|---|---|
| `at(position)` | Returns the value of the element located at `position` in the vector.<br>Example:<br>`x = vect.at(5); // Assigns the value of vect[5] to x.` |
| `capacity()` | Returns the maximum number of elements that may be stored in the vector without additional memory being allocated. (This is not the same value as returned by the `size` member function).<br>Example:<br>`x = vect.capacity(); // Assigns the capacity of vect to x.` |
| `clear()` | Clears a vector of all its elements.<br>Example:<br>`vect.clear(); // Removes all the elements from vect.` |
| `empty()` | Returns `true` if the vector is empty. Otherwise, it returns `false`.<br>Example:<br>`if (vect.empty()) // If the vector is empty<br>cout << "The vector is empty."; // the message is displayed.` |
| `pop_back()` | Removes the last element from the vector.<br>Example:<br>`vect.pop_back(); // Removes the last element of vect, thus<br>// reducing its size by 1.` |
| `push_back(value)` | Stores a value in the last element of the vector. If the vector is full or empty, a new element is created.<br>Example:<br>`vect.push_back(7); // Stores 7 in the last element of vect.` |
| `reverse()` | Reverses the order of the elements in the vector (the last element becomes the first element, and the first element becomes the last element).<br>Example:<br>`vect.reverse(); // Reverses the order of the element in vect.` |
| `resize(n)`<br>`resize(n, value)` | Resizes a vector to have `n` elements, where `n` is greater than the vector’s current size. If the optional value argument is included, each of the new elements will be initialized with that value.<br>Example where `vect` currently has 4 elements:<br>`vect.resize(6, 99); // Adds two elements to the end of the vector,<br>// each initialized to 99.` |
| `size()` | Returns the number of elements in the vector.<br>Example:<br>`numElements = vect.size();` |
| `swap(vector2)` | Swaps the contents of the vector with the contents of `vector2`.<br>Example:<br>`vect1.swap(vect2); // Swaps the contents of vect1 and vect2.` |

## Checkpoint

- 8.27 What header file must you #include in order to define vector objects?
- 8.28 Write definition statements for the following three vector objects: frogs (an empty vector of ints), lizards (a vector of 20 doubles), and toads (a vector of 100 chars, with each element initialized to 'z').
- 8.29 Define gators to be an empty vector of ints and snakes to be a 10-element vector of doubles. Then write a statement that stores the value 27 in gators and a statement that stores the value 12.897 in element 4 of snakes.

### Arrays of Objects*

**CONCEPT:** Elements of arrays can be class objects.

Earlier in this chapter you learned that all the elements in an array must be of the same data type. So far we have only used arrays of simple data types, like int arrays and string arrays. However, arrays can also hold more complex data types, such as programmer-defined structures or objects. All that is required is that each element hold a structure of the same type or an object of the same class.

Let's look at arrays of objects. You define an array of objects the same way you define any array. If, for example, a class named Circle has been defined, here is how you would create an array that can hold four Circle objects:

```
Circle circle[4];
```

The four objects are circle[0], circle[1], circle[2], and circle[3].

Notice that the name of the class is circle, with a capital C. The name of the array is circle, with a lowercase c. You will recall from Chapter 7, that the convention is to begin the name of a class with a capital letter and the name of a variable or object with a lowercase letter. Calling a class function for one of these objects is just like calling a class function for any other object, except that a subscript must be included to identify which of the objects in the array is being referenced. For example, the following statement would call the findArea function of circle[2].

```
circle[2].findArea();
```

Program 8-28 illustrates these ideas by creating and using an array of Circle class objects. Here is the definition of the Circle class it uses. It is a variation of the Circle class introduced in Chapter 7.

* This section should be skipped if Chapter 7 has not yet been covered.
