
## LISTING 12.6 TestGenericStackWithTemplateFunction.cpp

```
#include <iostream>
#include <string>
#include "GenericStack.h"       GenericStack header
using namespace std;

template <typename T>
void printStack(Stack<T>& stack)   Stack<T> parameter
{
    while (!stack.empty())
    {
        cout << stack.pop() << " ";
    }
    cout << endl;
}

int main()
{
    // Create a stack of int values
    Stack<int> intStack;
    for (int i = 0; i < 10; i++)
        intStack.push(i);
    printStack(intStack);              invoke printStack

    // Create a stack of strings
    Stack<string> stringStack;
    stringStack.push("Chicago");
    stringStack.push("Denver");
    stringStack.push("London");
    printStack(stringStack);           invoke printStack

    return 0;
}
```

The generic class name `Stack<T>` is used as a parameter type in a *template function* (line 7).

![](img/ee1edca5e149dc7b6a059a942086b278_491_0.png)

**Note** C++ allows you to assign a *default type* for a type parameter in a class template. For example, you may assign `int` as a default type in the generic `Stack` class as follows:
`template<typename T = int>`
`class Stack`
`{`
`...`
`};`
You can now declare an object using the default type like this:
`Stack<> stack; // stack is a stack for int values`
You can use default type only in class templates, not in function templates.

![](img/ee1edca5e149dc7b6a059a942086b278_491_1.png)

**Note** You also can use *nontype parameters* along with type parameters in a template prefix. For example, you may declare the array capacity as a parameter for the `Stack` class as follows:
```
template<typename T, int capacity>
class Stack
{
    ...
    private:
    T elements[capacity];
    int size;
};
```

So, when you create a stack, you can specify the capacity for the array. For example,
`Stack<string, 500> stack;`
declares a stack that can hold up to 500 strings.

static members

**Note**
You can define static members in a template class. Each template specialization has its
own copy of a static data field.

### 12.9 Do you have to use the template prefix for each function in the class definition? Do you have to use the template prefix for each function in the class implementation?

### 12.10 What is wrong in the following code?

```
template<typename T = int>
void printArray(const T list[], int arraySize)
{
    for (int i = 0; i < arraySize; i++)
    {
        cout << list[i] << " ";
    }
    cout << endl;
}
```

### 12.11 What is wrong in the following code?

```
template<typename T>
class Foo
{
public:
    Foo();
    T f1(T value);
    T f2();
};

Foo::Foo()
{
    ...
}

T Stack::f1(T value)
{
    ...
}

T Stack::f2()
{
    ...
}
```

### 12.12 Suppose the template prefix for the Stack class is

```
template<typename T = string>
```

Can you create a stack of strings using the following?

`Stack stack;`

## 12.5 Improving the Stack Class

This section implements a dynamic stack class.

There is a problem in the Stack class. The elements of the stack are stored in an array with a fixed size 100 (see line 16 in Listing 12.4). So, you cannot store more than 100 elements in a stack. You could change 100 to a larger number, but if the actual stack is small, this would waste space. One way to resolve this dilemma is to allocate more memory dynamically when needed.

The size property in the Stack<T> class represents the number of elements in the stack. Let us add a new property named capacity that represents the current size of the array for storing the elements. The no-arg constructor of Stack<T> creates an array with capacity 16. When you add a new element to the stack, you may need to increase the array size in order to store the new element if the current capacity is full.

How do you increase the array capacity? You cannot do so, once the array is declared. To circumvent this restriction, you may create a new, larger array, copy the contents of the old array to this new one, and delete the old array.

The improved Stack<T> class is shown in Listing 12.7.

```
LISTING 12.7 ImprovedStack.h

1 #ifndef IMPROVEDSTACK_H
2 #define IMPROVEDSTACK_H
3
4
5 template<typename T>
6 class Stack
7 {
8 public:
9 Stack();
10 Stack(const Stack& stack);
11
12 bool empty() const;
13 T peek() const;
14 void push(T value);
15 T pop();
16 int getSize() const;
17
18 private:
19 T* elements;
20 int size;
21 int capacity;
22 void ensureCapacity();
23 };
24
25 template<typename T>
26 Stack<T>::Stack(): size(0), capacity(16)
27 {
28 elements = new T[capacity];
29 }
30
31 template<typename T>
32 Stack<T>::Stack(const Stack& stack)
{ elements = new T[stack.capacity];
33 size = stack.size;
34 capacity = stack.capacity;
35 for (int i = 0; i < size; i++)
36 {
37 elements[i] = stack.elements[i];
38 }
39 }
40
41 template<typename T>
42 Stack<T>::~Stack()
43 {
44 delete [] elements;
45 }
46
47 template<typename T>
48 bool Stack<T>::empty() const
49 {
50 return size == 0;
51 }
52
53 template<typename T>
54 T Stack<T>::peek() const
55 {
56 return elements[size - 1];
57 }
58
59 template<typename T>
60 void Stack<T>::push(T value)
61 {
62 ensureCapacity();
63 elements[size++] = value;
64 }
65
66 template<typename T>
67 void Stack<T>::ensureCapacity()
68 {
69 if (size >= capacity)
70 {
71 T* old = elements;
72 capacity = 2 * size;
73 elements = new T[size * 2];
74
75 for (int i = 0; i < size; i++)
76 elements[i] = old[i];
77

78 delete [] old;
79 }
80 }
81
82 template<typename T>
83 T Stack<T>::pop()
84 {
85 return elements[--size];
86 }
87
88 template<typename T>
89 int Stack<T>::getSize() const
90 {
91 return size;
92 }
93
94 #endif
```

Since the internal array `elements` is dynamically created, a destructor must be provided to properly destroy the array to avoid memory leak (lines 42–46). Note that the array elements in Listing 12.4, GenericStack.h, are not allocated dynamically, so there is no need to provide a destructor in that case.

The `push(T value)` function (lines 60–65) adds a new element to the stack. This function first invokes `ensureCapacity()` (line 63), which ensures that there is a space in the array for the new element.

The `ensureCapacity()` function (lines 67–81) checks whether the array is full. If it is, create a new array that doubles the current array size, set the new array as the current array, copy the old array to the new array, and delete the old array (line 79). Please note that the syntax to destroy a dynamically created array is

```
delete [] elements; // Line 45
delete [] old; // Line 79
```

What happens if you mistakenly write the following?

```
delete elements; // Line 45
delete old; // Line 79
```

The program will compile and run fine for a stack of primitive-type values, but it is not correct for stack of objects. The statement `delete [] elements` first calls the destructor on each object in the `elements` array and then destroys the array, whereas the statement `delete elements` calls the destructor only on the first object in the array.

### 12.13 What is wrong if line 79 in Listing 12.7 ImprovedStack.h is replaced by `delete old;`

![](img/ee1edca5e149dc7b6a059a942086b278_495_0.png)

## 12.6 The C++ vector Class

C++ contains a generic `vector` class for storing a list of objects.

You can use an array to store a collection of data such as strings and `int` values. There is a serious limitation: The array size is fixed when the array is created. C++ provides the `vector` class, which is more flexible than arrays. You can use a `vector` object just like an array, but a vector’s size can grow automatically if needed.

To create a vector, use the syntax: `vector<elementType> vectorName;`

For example, `vector<int> intVector;`

creates a vector to store `int` values.

`vector<string> stringVector;`

creates a vector to store `string` objects.

Figure 12.2 lists several frequently used functions in the vector class in a UML class diagram.

![](img/ee1edca5e149dc7b6a059a942086b278_495_1.png)

![](img/ee1edca5e149dc7b6a059a942086b278_495_2.png)
