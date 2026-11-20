
The merge() function removes elements from the list that you supply as an argument and inserts them in the list for which the function is called. The function then sorts the contents of the extended list into ascending order by default, or into some other order determined by a function object that you supply as a second argument to the merge() function. Both lists must be ordered appropriately before you call merge(); in other words, the lists must be ordered in the way that you want the final combined list to be ordered. Here’s a fragment showing how you might use it:

```cpp
int data[] = {1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3);      // 1 2 3
list<int> values(data+1, data+8);     // 2 3 4 5 6 7 8
numbers.merge(values);                // 1 2 2 3 3 4 5 6 7 8
```

This merges the contents of values into numbers, so values will be empty after this operation. The merge() function that accepts a single argument orders the result in ascending sequence by default, and because the values in both lists are already ordered, you don’t need to sort them. To merge the same lists in descending sequence, the code would be as follows:

```cpp
numbers.sort(greater<int>());         // 3 2 1
values.sort(greater<int>());          // 8 7 6 5 4 3 2
numbers.merge(values, greater<int>()); // 8 7 6 5 4 3 3 2 2 1
```

Here you use the greater<int>() function object that is defined in the functional header to specify that the lists should be sorted in descending sequence and that they should be merged into the same sequence.

The remove_if() function removes elements from a list based on the result of applying a unary predicate, I’m sure you’ll recall that a unary predicate is a function object that applies to a single argument and returns a bool value, true or false. If the result of applying the predicate to an element is true, then the element will be deleted from the list. Typically, you would define your own predicate to do this. This involves defining your own class template for the function object that you want, while the STL defines the unary_function<T, R> base template for use in this context. This template just defines types that will be inherited by the derived class that specifies your function object type. The base class template is defined as follows:

```cpp
template<class Arg, class Result>
struct unary_function
{ // base class for unary functions
    typedef Arg argument_type;
    typedef Result result_type;
};
```

This defines argument_type and result_type as standardized types for use in your definition of the operator() function. You must use this base template if you want to use your predicates with function adapters.

The way in which you can use the remove_if() function is best explained with a specific application, so let’s try this in a working example.

## TRY IT OUT Defining a Predicate for Filtering a List

Here's how you could define a template for a function object based on the helper template from the STL, which you could then use to remove negative values from a list:

```cpp
// function_object.h
// Unary predicate to identify negative values
// pragma once
#include <functional>

template <class T> class is_negative: public std::unary_function<T, bool>
{
public:
    result_type operator()(argument_type& value)
    {
        return value < 0;
    }
};
```

This predicate works with any numeric type. The base template is very useful in that it standardizes the representation of the argument and return types for the predicate, and this is required if you want your function object to be usable with function adapters. Function adapters allow function objects to be used in combination to provide more complex functions. You should be able to see how you could define unary predicates for filtering a list in other ways — selecting even or odd numbers for example, or multiples of a given number, or numbers falling within a given range.

If you are not concerned about the use of your predicate with function adapters, you could define the template very easily without the base class template:

```cpp
// function_object.h
// Unary predicate to identify negative values
// pragma once

template <class T> class is_negative
{
public:
    bool operator()(T value)
    {
        return value<0;
    }
};
```

You don't need the #include directive for <functional> here because you are not using the base template. This definition is simple, and perhaps easier to understand, but I included the original version just to show how you use the base template. You will want to do this if you intend to use your predicate in a more general context, in particular if you want to use it with function adapters. I'll create the example with the first version, but you can use either version, or perhaps try both.

To make the example more interesting, I'll include function templates both for inputting data to a list and for writing out the contents of a list. Here's the program to make use of your predicate:

```cpp
// Ex10_06.cpp
// Using the remove_if() function for a list
#include <iostream>
#include <list>
#include <functional>
#include "function_object.h"

using std::cin;
using std::cout;
using std::endl;
using std::list;
using std::greater;

// Template function to list the contents of a list
template <class T>
void listlist(list<T>& data)
{
  for(auto iter = data.begin(); iter != data.end(); iter++)
    cout << *iter << " ";
  cout << endl;
}

// Template function to read data from cin and store it in a list
template <class T>
void loadlist(list<T>& data)
{
  T value = T();
  while(cin >> value , value != T()) //Read non-zero values
    data.push_back(value);
}

int main()
{
  // Process integers
  list<int> numbers;
  cout << "Enter non-zero integers separated by spaces. Enter 0 to end."
    << endl;
  loadlist(numbers);
  cout << "The list contains: " << endl;
  listlist(numbers);
  numbers.remove_if(is_negative<int>());
  cout << "After applying the remove_if() function the list contains."
    << endl;
  listlist(numbers);

  // Process floating-point values
  list<double> values;
  cout << endl
    << "Enter non-zero values separated by spaces. Enter 0 to end."
    << endl;
  loadlist(values);
  cout << "The list contains: " << endl;
  listlist(values);
  values.remove_if(is_negative<double>());
  cout << "After applying the remove_if() function the list contains:" << endl;
  listlist(values);
  return 0;
}
```

code snippet Ex10_06.cpp

Here's some sample output from this program:

```
Enter non-zero integers separated by spaces. Enter 0 to end.
23 -4 -5 66 87 89 -22 34 -34 78 62 -9 99 -19 0
The list contains:
23 -4 -5 66 87 89 -22 34 -34 78 62 -9 99 -19
After applying the remove_if() function the list contains:
23 66 87 89 34 78 62 99
Enter non-zero values separated by spaces. Enter 0 to end.
2.5 -3.1 5.5 100 -99 -.075 1.075 13 -12.1 13.2 0
The list contains:
2.5 -3.1 5.5 100 -99 -0.075 1.075 13 -12.1 13.2
After applying the remove_if() function the list contains:
2.5 5.5 100 1.075 13 13.2
```

## How It Works

The output shows that the predicate works for values of type int and type double. The remove_if() function applies the predicate to each element in a list in turn, and deletes the elements for which the predicate returns true.

The body of the loadlist<T>() template function that reads the input is:

```cpp
T value = T();
while(cin >> value , value != T()) //Read non-zero values
    data.push_back(value);
```

The local variable value is defined as type T, the type parameter for the template, so this will be of whatever type you use to instantiate the function. Because value is a template type, you initialize it using the no-arg constructor. The input is read in the while loop, and values continue to be read until you enter zero, in which case the last expression in the while loop condition will be false, thus ending the loop.

The body of the listlist<T>() function template is also very straightforward:

```cpp
for(auto iter = data.begin(); iter != data.end(); iter++)
    cout << *iter << " ";
cout << endl;
```

Note how you can use auto, even in a template. This deduces the type list<T>::iterator for the for loop control variable, which maps to the type required for the iterator for the list container that is passed as the argument. The output is produced by dereferencing the iterator in the way you have seen before.

If you wanted to try out the merge() function within this example, you could add the following code before the return statement in main():
