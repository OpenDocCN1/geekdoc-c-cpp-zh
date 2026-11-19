
## LISTING 12.3 GenericSort.cpp

```cpp
1 #include <iostream>
2 #include <string>
3 #include <string>
4 using namespace std;
5 
6 template<typename T>
7 void sort(T* list[], int listSize)
8 {
9   for (int i = 0; i < listSize; i++)
10   {
11     // Find the minimum in the list[i..listSize-1]
12     T currentMin = list[i];
13     int currentMinIndex = i;
14 
15     for (int j = i + 1; j < listSize; j++)
16     {
17       if (currentMin > list[j])
18       {
19         currentMin = list[j];
20         currentMinIndex = j;
21       }
22     }
23 
24     // Swap list[i] with list[currentMinIndex] if necessary;
25     if (currentMinIndex != i)
26     {
27       list[currentMinIndex] = list[i];
28       list[i] = currentMin;
29     }
30   }
31 }
32 
33 template<typename T>
34 void printArray(const T list[], int listSize)
35 {
36   for (int i = 0; i < listSize; i++)
37     cout << list[i] << " ";
38 
39   cout << endl;
40 }
41 
42 int main()
43 {
44   int list1[] = { 3, 5, 1, 0, 2, 8, 7};
45   sort(list1, 7);
46   printArray(list1, 7);
47 
48   double list2[] = {3.5, 0.5, 1.4, 0.4, 2.5, 1.8, 4.7};
49   printArray(list2, 7);
50 
51   string list3[] = {"Atlanta", "Denver", "Chicago", "Dallas"};
52   printArray(list3, 4);
53 
54   return 0;
55 }
56 
57 }
```

![](img/ee1edca5e149dc7b6a059a942086b278_486_0.png)

Two template functions are defined in this program. The template function sort (lines 5–30) uses the type parameter T to specify the element type in an array. This function is identical to the selectionSort function except that the parameter double is replaced by a generic type T.

The template function printArray (lines 32–40) uses the type parameter T to specify the element type in an array. This function displays all the elements in the array to the console.

The main function invokes the sort function to sort an array of int, double, and string values (lines 45, 49, 53) and invokes the printArray function to display these arrays (lines 46, 50, 54).

> **Tip** When you define a generic function, it is better to start with a nongeneric function, debug and test it, and then convert it to a generic function.

## 12.8 Suppose you define the swap function as follows:

```cpp
template<typename T>
void swap(T& var1, T& var2)
{
    T temp = var1;
    var1 = var2;
    var2 = temp;
}
```

What is wrong in the following code?

```cpp
int main()
{
    int v1 = 1;
    int v2 = 2;
    swap(v1, v2);
    double d1 = 1;
    double d2 = 2;
    swap(d1, d2);
    swap(v1, d2);
    swap(1, 2);
    return 0;
}
```

## 12.4 Class Templates

You can define generic types for a class.

In the preceding sections, you defined template functions with type parameters for the function. You also can define template classes with type parameters for the class. The type parameters can be used everywhere in the class where a regular type appears.

Recall that the StackOfIntegers class, defined in Section 10.9, “Case Study: The StackOfInteger Class,” can be used to create a stack for int values. Here is a copy of the class with its UML class diagram, as shown in Figure 12.1a.

### (a)

| StackOfIntegers |
|---|
| -elements[100]: int |
| -size: int |
| +StackOfIntegers() |
| +empty(): bool const |
| +peek(): int const |
| +push(value: int): void |
| +pop(): int |
| +getSize(): int const |

### (b)

| Stack<T> |
|---|
| -elements[100]: T |
| -size: int |
| +Stack() |
| +empty(): bool const |
| +peek(): T const |
| +push(value: T): void |
| +pop(): T |
| +getSize(): int const |

## FIGURE 12.1 Stack<T> is a generic version of the Stack class.

```cpp
1 #ifndef STACK_H
2 #define STACK_H
3 
4 class StackOfIntegers
5 {
6 public:
7 StackOfIntegers();
8 bool empty() const;
9 int peek() const;
10 void push(int value);
11 int pop();
12 int getSize() const;
13 
14 private:
15 int elements[100];
16 int size;
17 };
18 
19 StackOfIntegers::StackOfIntegers()
20 {
21 size = 0;
22 }
23 
24 bool StackOfIntegers::empty() const
25 {
26 return size == 0;
27 }
28 
29 int StackOfIntegers::peek() const
30 {
31 return elements[size - 1];
32 }
33 
34 void StackOfIntegers::push(int value)
35 {
36 elements[size++] = value;
37 }
38 
39 int StackOfIntegers::pop()
40 {
41 return elements[--size];
42 }
43 
44 int StackOfIntegers::getSize() const
45 {
46     return size;
47 }
48
49 #endif
```

By replacing the highlighted `int` in the preceding code with `double`, `char`, or `string`,
you easily can modify this class to define classes such as `StackOfDouble`, `StackOfChar`,
and `StackOfString` for representing a stack of `double`, `char`, and `string` values. But,
instead of writing almost identical code for these classes, you can define just one template
class that works for the element of any type. Figure 12.1b shows the UML class diagram for
the new generic `Stack` class. Listing 12.4 defines a generic stack class for storing elements
of a generic type.

## LISTING 12.4 GenericStack.h

template prefix

type parameter

type parameter

function template

function template

function template

function template

```cpp
1  #ifndef STACK_H
2  #define STACK_H
3
4  template<typename T>
5  class Stack
6  {
7  public:
8      Stack();
9      bool empty() const;
10     T peek() const;
11     void push(T value);
12     T pop();
13     int getSize() const;
14
15  private:
16     T elements[100];
17     int size;
18 };
19
20 template<typename T>
21 Stack<T>::Stack()
22 {
23     size = 0;
24 }
25
26 template<typename T>
27 bool Stack<T>::empty() const
28 {
29     return size == 0;
30 }
31
32 template<typename T>
33 T Stack<T>::peek() const
34 {
35     return elements[size - 1];
36 }
37
38 template<typename T>
39 void Stack<T>::push(T value)
40 {
41     elements[size++] = value;
42 }
template<typename T>
T Stack<T>::pop()
{
    return elements[--size];
}
template<typename T>
int Stack<T>::getSize() const
{
    return size;
}
#endif
```

The syntax for class templates is basically the same as that for function templates. You place the `template` prefix before the class definition (line 4), just as you place the template prefix before the function template.

```
template<typename T>
```

The type parameter can be used in the class just like any regular data type. Here, the type `T` is used to define functions `peek()` (line 10), `push(T value)` (line 11), and `pop()` (line 12). `T` also is used in line 16 to declare array `elements`.

The constructors and functions are defined the same way as in regular classes, except that the constructors and functions themselves are templates. So, you have to place the template prefix before the constructor and function header in the implementation. For example,

```
template<typename T>
Stack<T>::Stack()
{
    size = 0;
}
```

```
template<typename T>
bool Stack<T>::empty()
{
    return size == 0;
}
```

```
template<typename T>
T Stack<T>::peek()
{
    return elements[size - 1];
}
```

Note also that the class name before the scope resolution operator `::` is `Stack<T>`, not `Stack`.

> **Tip**
> GenericStack.h combines class definition and class implementation into one file.
> Normally, you put class definition and class implementation into two separate files.
> For class templates, however, it is safer to put them together, because some compilers
> cannot compile them separately.

Listing 12.5 gives a test program that creates a stack for `int` values in line 9 and a stack for strings in line 18.

## LISTING 12.5 TestGenericStack.cpp

```cpp
#include <iostream>
#include <string>
#include "GenericStack.h"
using namespace std;
int main()
{
    // Create a stack of int values
    Stack<int> intStack;
    for (int i = 0; i < 10; i++)
        intStack.push(i);
    while (!intStack.empty())
    {
        cout << intStack.pop() << " ";
        cout << endl;
    }
    // Create a stack of strings
    Stack<string> stringStack;
    stringStack.push("Chicago");
    stringStack.push("Denver");
    stringStack.push("London");
    while (!stringStack.empty())
    {
        cout << stringStack.pop() << " ";
        cout << endl;
    }
    return 0;
}
```

9 8 7 6 5 4 3 2 1 0
London Denver Chicago

To declare an object from a template class, you have to specify a concrete type for the type parameter T. For example,

```
Stack<int> intStack;
```

This declaration replaces the type parameter T with int. So, intStack is a stack for int values. The object intStack is just like any other object. The program invokes the push function on intStack to add ten int values to the stack (line 11), and displays the elements from the stack (lines 13-14).

The program declares a stack object for storing strings in line 18, adds three strings in the stack (lines 19-21), and displays the strings from the stack (line 24).

Note the code in lines 9-11:

```
while (!intStack.empty())
{
    cout << intStack.pop() << " ";
    cout << endl;
}
```

and in lines 23-25:

```
while (!stringStack.empty())
{
    cout << stringStack.pop() << " ";
    cout << endl;
}
```

These two fragments are almost identical. The difference is that the former operates on intStack and the latter on stringStack. You can define a function with a stack parameter to display the elements in the stack. The new program is shown in Listing 12.6.
