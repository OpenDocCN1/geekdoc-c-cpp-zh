

## 图 14-1 多态栈抽象的接口

```cpp
/*
 * File: stack.h
 *
 * This interface exports the Stack class, which implements a collection
 * that processes values in a last-in/first-out (LIFO) order.
 */

#ifndef _stack_h
#define _stack_h

/*
 * Class: Stack<ValueType>
 *
 * This class models a linear structure called a stack in which values are
 * added and removed only from one end. This discipline gives rise to a
 * last-in/first-out behavior (LIFO) that is the defining feature of
 * stacks. The fundamental stack operations are push (add to top) and pop
 * (remove from top).
 */

template <typename ValueType>
class Stack {
   public:
/*
 * Constructor: Stack
 * Usage: Stack<ValueType> stack;
 * ------------------------------
 * Initializes a new empty stack.
 */

   Stack();

/*
 * Destructor: ~Stack
 * Usage: (usually implicit)
 * --------------------------
 * Frees any heap storage associated with this stack.
 */

   ~Stack();

/*
 * Method: size
 * Usage: int n = stack.size();
 * ------------------------------
 * Returns the number of values in this stack.
 */

   int size();
```

## 图 14-1 多态栈抽象的接口（续）

```cpp
/* Method: isEmpty
 * Usage: if (stack.isEmpty()) . . .
 * Returns true if this stack contains no elements.
 */
bool isEmpty();

/* Method: clear
 * Usage: stack.clear();
 * Removes all elements from this stack.
 */
void clear();

/* Method: push
 * Usage: stack.push(value);
 * Pushes the specified value onto this stack.
 */
void push(ValueType value);

/* Method: pop
 * Usage: ValueType top = stack.pop();
 * Removes the top element from this stack and returns it. This
 * method signals an error if called on an empty stack.
 */
ValueType pop();

/* Method: peek
 * Usage: ValueType top = stack.peek();
 * Returns the value of top element from this stack, without removing
 * it. This method signals an error if called on an empty stack.
 */
ValueType peek();

#include "stackpriv.h"
};

#include "stackimpl.cpp"
#endif
```

## 图 14-2 多态栈的 stackpriv.h 文件内容

```cpp
/*
 * File: stackpriv.h
 * -----------
 * This file contains the private section for the array-based
 * implementation of the Stack class.
 */

private:

static const int INITIAL_CAPACITY = 10;

/* Instance variables */

ValueType *array;    /* A dynamic array of the elements    */
int count;           /* The number of elements on the stack */
int capacity;        /* The allocated size of the array     */

/* Private method prototypes */

void expandCapacity();

/* Make it illegal to copy stacks */

Stack(const Stack & value) { }
const Stack & operator=(const Stack & rhs) { return *this; }
```

实现文件的转换过程遵循类似的思路。例如，在 CharStack 实现中包含以下方法

```cpp
void CharStack::push(char ch) {
   if (count == capacity) expandCapacity();
   elements[count++] = ch;
}
```

你需要用以下模板方法替换该定义：

```cpp
template <typename ValueType>
void Stack<ValueType>::push(ValueType value) {
   if (count == capacity) expandCapacity();
   elements[count++] = value;
}
```

请注意，函数体本身没有任何实质性变化；实现函数体中唯一的区别是，参数名 ch 已不再适用于通用栈实现，已被替换为更通用的名称。

然而，类定义中还需要做一项额外的更改。为了让编译器能够创建通用模板的具体类实例，它必须能够访问接口和实现。为了实现这一目标，你可以直接将实现包含在头文件中，但这会产生不良影响，即向客户端暴露实现细节。一种有用的策略是向编译器提供这些细节，同时对客户端隐藏它们，即使用 #include 机制在需要时读入实现。

图 14-1 所示的 stack.h 接口说明了这种技术的使用。接口文件具有以下总体结构，这也是本书中模板类的典型结构：

```cpp
template <typename ValueType>
class Stack {
public:
    // prototypes for the exported methods in the class
    #include "stackpriv.h"
};
#include "stackimpl.cpp"
```

图 14-2 中的 stackpriv.h 文件是 Stack 类定义的一部分，因此出现在类作用域内。图 14-3 中的 stackimpl.cpp 文件实现了类的方法，但在逻辑上位于类定义之外。出于此原因，实现的 #include 行出现在类定义本身的右花括号之后。

如果你仔细查看 stackimpl.cpp 中实现的代码，会发现它包含一些与接口文件中看到的类似的样板代码。实现文件的全部内容都包含在以下预处理器行中：

```cpp
#ifdef _stack_h
code that implements the class
#endif
```

这些行确保只有在从定义 _stack_h 符号的 stack.h 接口包含此文件时，才会编译实现代码。如果你尝试独立编译 stackimpl.cpp 文件，编译器会简单地忽略其内容。某些编程环境会自动编译所有 .cpp 文件，因此确保在不需要时不编译此代码非常重要。

## 图 14-3 多态栈的 stackImpl.cpp 文件内容

```cpp
/* 
 * File:   stackImpl.cpp 
 * 
 * This file contains the array-based implementation of the 
 * Stack class. 
 */
#ifdef _stack_h
#include "error.h"
/* 
 * Implementation notes: Stack constructor 
 * The constructor must allocate the array storage for the stack elements 
 * and initialize the fields of the object. 
 */
template <typename ValueType>
Stack<ValueType>::Stack() {
    capacity = INITIAL_CAPACITY;
    array = new ValueType[capacity];
    count = 0;
}
/* 
 * Implementation notes: ~Stack 
 * The destructor frees any heap memory allocated by the class, which 
 * is just the dynamic array of elements. 
 */
template <typename ValueType>
Stack<ValueType>::~Stack() {
    delete[] array;
}
template <typename ValueType>
int Stack<ValueType>::size() {
    return count;
}
template <typename ValueType>
bool Stack<ValueType>::isEmpty() {
    return count == 0;
}
template <typename ValueType>
void Stack<ValueType>::clear() {
    count = 0;
}
```

## 图 14-3 多态栈的 stackImpl.cpp 文件内容（续）

```cpp
/*
 * Implementation notes: push
 *
 * This function must first check to see whether there is enough room for
 * the value and expand the array storage if necessary.
 */
template <typename ValueType>
void Stack<ValueType>::push(ValueType ch) {
    if (count == capacity) expandCapacity();
    array[count++] = ch;
}

/*
 * Implementation notes: pop, peek
 *
 * These functions must check for an empty stack and report an
 * error if there is no top element.
 */
template <typename ValueType>
ValueType Stack<ValueType>::pop() {
    if (isEmpty()) error("pop: Attempting to pop an empty stack");
    return array[--count];
}

template <typename ValueType>
ValueType Stack<ValueType>::peek() {
    if (isEmpty()) error("peek: Attempting to peek at an empty stack");
    return array[count - 1];
}

/*
 * Implementation notes: expandCapacity
 *
 * This private method doubles the capacity of the elements array whenever
 * it runs out of space. To do so, it must copy the pointer to the old
 * array, allocate a new array with twice the capacity, copy the values
 * from the old array to the new one, and finally free the old storage.
 */
template <typename ValueType>
void Stack<ValueType>::expandCapacity() {
    ValueType *oldArray = array;
    capacity *= 2;
    array = new ValueType[capacity];
    for (int i = 0; i < count; i++) {
        array[i] = oldArray[i];
    }
    delete[] oldArray;
}
#endif
```

