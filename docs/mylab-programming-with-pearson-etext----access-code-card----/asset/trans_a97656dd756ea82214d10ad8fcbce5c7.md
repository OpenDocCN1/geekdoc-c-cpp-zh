

specializations (such as “Stack of doubles,” “Stack of ints,” “Stack of Employees,” “Stack of Bill’s,” etc.) used in a program.

> **常见编程错误 18.1**
> 
> 要使用用户定义的类型创建模板特化，该用户定义的类型必须满足模板的要求。例如，模板可能使用 < 比较用户定义类型的对象以确定排序顺序，或者模板可能在用户定义类型的对象上调用特定的成员函数。如果用户定义的类型没有重载所需的运算符或提供所需的函数，则会发生编译错误。

## 创建类模板 Stack<T>

The Stack class-template definition in Fig. 18.1 looks like a conventional class definition, with a few key differences. First, it’s preceded by line 7

```
template< typename T >
```

All class templates begin with keyword template followed by a list of template parameters enclosed in angle brackets (< and >); each template parameter represents a type that must be preceded by either the interchangeable keywords typename or class. The type parameter T acts as a placeholder for the Stack’s element type. The names of type parameters must be unique inside a template definition. You need not specifically use identifier T—any valid identifier can be used. The element type is mentioned generically throughout the Stack class-template definition as T (lines 12, 18 and 42). The type parameter becomes associated with a specific type when you create an object using the class template—at that point, the compiler generates a copy of the class template in which all occurrences of the type parameter are replaced with the specified type. Another key difference is that we did not separate the class template’s interface from its implementation.

> **软件工程观察 18.2**
> 
> 模板通常定义在头文件中，然后在相应的客户端源代码文件中 #include 它们。对于类模板，这意味着成员函数也定义在头文件中——通常位于类定义的主体内，如图 18.1 所示。

```
1 // Fig. 18.1: Stack.h
2 // Stack class template.
3 #ifndef STACK_H
4 #define STACK_H
5 #include <deque>
6
7 template< typename T >
8 class Stack
9 {
10 public:
11 // return the top element of the Stack
12 T& top()
13 {
14 return stack.front();
15 } // end function template top
```

```
// push an element onto the Stack
void push( const T &pushValue )
{
   stack.push_front( pushValue );
} // end function template push

// pop an element from the stack
void pop()
{
   stack.pop_front();
} // end function template pop

// determine whether Stack is empty
bool isEmpty() const
{
   return stack.empty();
} // end function template isEmpty

// return size of Stack
size_t size() const
{
   return stack.size();
} // end function template size

private:
std::deque< T > stack; // internal representation of the Stack
}; // end class template Stack

#endif
```

图 18.1 | Stack 类模板。（第 2 部分，共 2 部分）。

## 类模板 Stack<T> 的数据表示

Section 15.7.1 showed that the Standard Library's stack adapter class can use various containers to store its elements. Of course, a stack requires insertions and deletions only at its top. So, for example, a vector or a deque could be used to store the stack's elements. A vector supports fast insertions and deletions at its back. A deque supports fast insertions and deletions at its front and its back. A deque is the default representation for the Standard Library's stack adapter because a deque grows more efficiently than a vector. A vector is maintained as a contiguous block of memory—when that block is full and a new element is added, the vector allocates a larger contiguous block of memory and copies the old elements into that new block. A deque, on the other hand, is typically implemented as list of fixed-size, built-in arrays—new fixed-size built-in arrays are added as necessary and none of the existing elements are copied when new items are added to the front or back. For these reasons, we use a deque (line 42) as the underlying container for our Stack class.

## 类模板 Stack<T> 的成员函数

The member-function definitions of a class template are function templates, but are not preceded with the template keyword and template parameters in angle brackets (< and >) when they're defined within the class template's body. As you can see, however, they do use the class template's template parameter T to represent the element type. Our Stack class template does not define its own constructors—the default constructor provided by the compiler will invoke the deque's default constructor. We also provide the following member functions in Fig. 18.1:

- top (lines 12–15) returns a reference to the Stack's top element.
- push (lines 18–21) places a new element on the top of the Stack.
- pop (lines 24–27) removes the Stack's top element.
- isEmpty (lines 30–33) returns a bool value—true if the Stack is empty and false otherwise.
- size (lines 36–39) returns the number of elements in the Stack.

Each of these member functions delegates its responsibility to the appropriate member function of class template deque.

## 在类模板定义之外声明类模板的成员函数

Though we did not do so in our Stack class template, member-function definitions can appear outside a class template definition. If you do this, each must begin with the template keyword followed by the same set of template parameters as the class template. In addition, the member functions must be qualified with the class name and scope resolution operator. For example, you can define the pop function outside the class-template definition as follows:

```
template< typename T >
inline void Stack<T>::pop()
{
   stack.pop_front();
} // end function template pop
```

Stack<T>:: indicates that pop is in the scope of class Stack<T>. The Standard Library's container classes tend to define all their member functions inside their class definitions.

## 测试类模板 Stack<T>

Now, let's consider the driver (Fig. 18.2) that exercises the Stack class template. The driver begins by instantiating object doubleStack (line 9). This object is declared as a Stack<double> (pronounced “Stack of double”). The compiler associates type double with type parameter T in the class template to produce the source code for a Stack class with elements of type double that actually stores its elements in a deque<double>.

Lines 16–21 invoke push (line 18) to place the double values 1.1, 2.2, 3.3, 4.4 and 5.5 onto doubleStack. Next, lines 26–30 invoke top and pop in a while loop to remove the five values from the stack. Notice in the output of Fig. 18.2, that the values do pop off in last-in, first-out order. When doubleStack is empty, the pop loop terminates.

```
1 // Fig. 18.2: fig18_02.cpp
2 // Stack class template test program.
3 #include <iostream>
4 #include "Stack.h" // Stack class template definition
```

图 18.2 | Stack 类模板测试程序。（第 1 部分，共 3 部分）。

```cpp
using namespace std;

int main()
{
   Stack< double > doubleStack; // create a Stack of double
   const size_t doubleStackSize = 5; // stack size
   double doubleValue = 1.1; // first value to push

   cout << "\nPushing elements onto doubleStack\n";

   // push 5 doubles onto doubleStack
   for ( size_t i = 0; i < doubleStackSize; ++i )
   {
      doubleStack.push( doubleValue );
      cout << doubleValue << ' ';
      doubleValue += 1.1;
   } // end for

   cout << "\n\nPopping elements from doubleStack\n";

   // pop elements from doubleStack
   while ( !doubleStack.isEmpty() ) // loop while Stack is not empty
   {
      cout << doubleStack.top() << ' '; // display top element
      doubleStack.pop(); // remove top element
   } // end while

   cout << "\nStack is empty, cannot pop.\n";

   Stack< int > intStack; // create a Stack of int
   const size_t intStackSize = 10; // stack size
   int intValue = 1; // first value to push

   cout << "\nPushing elements onto intStack\n";

   // push 10 integers onto intStack
   for ( size_t i = 0; i < intStackSize; ++i )
   {
      intStack.push( intValue );
      cout << intValue << ' ';
   } // end for

   cout << "\n\nPopping elements from intStack\n";

   // pop elements from intStack
   while ( !intStack.isEmpty() ) // loop while Stack is not empty
   {
      cout << intStack.top() << ' '; // display top element
      intStack.pop(); // remove top element
   } // end while

   cout << "\nStack is empty, cannot pop." << endl;
} // end main
```

