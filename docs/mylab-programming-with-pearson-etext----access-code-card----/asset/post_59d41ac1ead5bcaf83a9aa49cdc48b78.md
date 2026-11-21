
## push_heap Algorithm

Line 40 uses the **push_heap** algorithm to *add a new value into a heap*. We take one element of array at a time, *append it to the end* of vector v and perform the **push_heap** operation. If the appended element is the only element in the vector, the vector is already a heap. Otherwise, **push_heap** rearranges the vector elements into a heap. Each time push_heap is called, it assumes that the last element currently in the vector (i.e., the one that's appended before the **push_heap** call) is the element being added to the heap and that all other elements in the vector are already arranged as a heap. The two iterator arguments to **push_heap** must be *random-access iterators*. A second version of this algorithm takes as a third argument a *binary predicate function* for comparing values.

## pop_heap Algorithm

Line 51 uses **pop_heap** to remove the **top** heap element. This algorithm assumes that the elements in the range specified by its two *random-access iterator* arguments are already a heap. Repeatedly removing the *top* heap element results in a sorted sequence of values. Algorithm **pop_heap** swaps the first heap element (v.begin()) with the *last heap element* (the element before v.end() - 1), then ensures that the elements up to, but not including, the last element still form a heap. Notice in the output that, after the **pop_heap** operations, the vector is *sorted in ascending order*. A second version of this algorithm takes as a third argument a *binary predicate function* for comparing values.

## C++11: is_heap and is_heap_until Algorithms

In addition to the make_heap, sort_heap, push_heap and pop_heap algorithms presented in Fig. 16.12, C++11 now includes the new algorithms is_heap and is_heap_until. The **is_heap** algorithm returns true if the elements in the specified range represent a heap. A second version of this algorithm takes as a third argument a *binary predicate function* for comparing values.

![](img/0310f3cd20c160f0738f75124d000f05_759_0.png)

![](img/0310f3cd20c160f0738f75124d000f05_759_1.png)

The **is_heap_until** algorithm checks the specified range of values and returns an iterator pointing to the last item in the range for which the elements up to, but not including, that iterator represent a heap.

## 16.3.13 min, max, minmax and minmax_element

Figure 16.13 demonstrates algorithms min, max, minmax and minmax_element.

```cpp
// Fig. 16.13: fig16_13.cpp
// Algorithms min, max, minmax and minmax_element.
#include <iostream>
#include <array>
#include <algorithm>
using namespace std;

int main()
{
   cout << "The minimum of 12 and 7 is: " << min( 12, 7 );
   cout << "\nThe maximum of 12 and 7 is: " << max( 12, 7 );
   cout << "\nThe minimum of 'G' and 'Z' is: " << min( 'G', 'Z' );
   cout << "\nThe maximum of 'G' and 'Z' is: " << max('G', 'Z');
   // determine which argument is the min and which is the max
   auto result1 = minmax({12, 7});
   cout << "\n\nThe minimum of 12 and 7 is: " << result1.first
   << "\nThe maximum of 12 and 7 is: " << result1.second;
   array< int, 10 > items = {3, 100, 52, 77, 22, 31, 1, 98, 13, 40};
   ostream_iterator< int > output(cout, " ");
   cout << "\n\nArray items contains: ";
   copy(items.cbegin(), items.cend(), output);
   auto result2 = minmax_element(items.cbegin(), items.cend());
   cout << "\n\nThe minimum element in items is: " << *result2.first
   << "\nThe maximum element in items is: " << *result2.second
   << endl; // end main
} // end main
```

The minimum of 12 and 7 is: 7
The maximum of 12 and 7 is: 12
The maximum of 'G' and 'Z' is: Z
The minimum of 'G' and 'Z' is: G
The minimum of 12 and 7 is: 7
The maximum of 12 and 7 is: 12

Array items contains: 3 100 52 77 22 31 1 98 13 40
The minimum element in items is: 1
The maximum element in items is: 100

### Fig. 16.13 | Algorithms min, max, minmax and minmax_element. (Part 2 of 2)

### Algorithms min and max with Two Parameters

Algorithms min and max (demonstrated in lines 10-13) determine the minimum and the maximum of two elements, respectively.

### C++11: min and max Algorithms with initializer_list Parameters

C++11 now includes overloaded versions of the algorithms min and max that each receive an initializer_list parameter and return the smallest or largest item in the list initializer that's passed as an argument. For example, the following statement returns 7:

```cpp
int minimum = min({10, 7, 14, 21, 17});
```

Each of these new min and max algorithms is overloaded with a version that takes as a second argument a binary predicate function for comparing values.

### C++11: minmax Algorithm

C++11 now includes the minmax algorithm (line 16) that receives two items and returns a pair in which the smaller item is stored in first and the larger item is stored in second. A second version of this algorithm takes as a third argument a binary predicate function for comparing values.

### C++11: minmax_element Algorithm

C++11 now includes the minmax_element algorithm (line 26) that receives two input iterators representing a range of elements and returns a pair of iterators in which first points to the smallest element in the range and second points to the largest. A second version of this algorithm takes as a third argument a binary predicate function for comparing values.

## 16.4 Function Objects

Many Standard Library algorithms allow you to pass a function pointer into the algorithm to help the algorithm perform its task. For example, the binary_search algorithm that we discussed in Section 16.3.6 is overloaded with a version that requires as its fourth parameter a function pointer that takes two arguments and returns a bool value. The algorithm uses this function to compare the search key to an element in the collection. The function returns true if the search key and element being compared are equal; otherwise, the function returns false. This enables binary_search to search a collection of elements for which the element type does not provide an overloaded equality < operator.

Any algorithm that can receive a function pointer can also receive an object of a class that overloads the function-call operator (parentheses) with a function named operator(), provided that the overloaded operator meets the requirements of the algorithm—in the case of binary_search, it must receive two arguments and return a bool. An object of such a class is known as a function object and can be used syntactically and semantically like a function or function pointer—the overloaded parentheses operator is invoked by using a function object's name followed by parentheses containing the arguments to the function. Most algorithms can use function objects and functions interchangeably. As you'll learn in Sections 16.5, C++11's lambda expressions can also be used where function pointers and function objects are used.

### Advantages of Function Objects Over Function Pointers

Function objects provide several advantages over function pointers. The compiler can inline a function object's overloaded operator() to improve performance. Also, since they're objects of classes, function objects can have data members that operator() can use to perform its task.

### Predefined Function Objects of the Standard Template Library

Many predefined function objects can be found in the header <functional>. Figure 16.14 lists several of the dozens of Standard Library function objects, which are all implemented as class templates. Section 20.8 of the C++ standard contains the complete list of function objects. We used the function object less<T> in the set, multiset and priority_queue examples, to specify the sorting order for elements in a container.

### Using the accumulate Algorithm

Figure 16.15 uses the accumulate numeric algorithm (introduced in Fig. 16.5) to calculate the sum of the squares of the elements in an array. The fourth argument to accumulate is a binary function object (that is, a function object for which operator() takes two arguments) or a binary function (that is, a function that takes two arguments). Function accumulate is demonstrated twice—once with a function pointer and once with a function object.
