

43 template<typename T>
44 T Stack<T>::pop()
45 {
46 return elements[--size];
47 }
48
49 template<typename T>
50 int Stack<T>::getSize() const
51 {
52 return size;
53 }
54
55 #endif
56

类模板的语法基本上与函数模板相同。你将模板前缀放在类定义之前（第4行），就像将模板前缀放在函数模板之前一样。

```
template<typename T>
```

类型参数可以在类中像任何常规数据类型一样使用。这里，类型T用于定义函数peek()（第10行）、push(T value)（第11行）和pop()（第12行）。T还在第16行用于声明数组元素。

构造函数和函数的定义方式与常规类相同，只不过构造函数和函数本身是模板。因此，你必须在实现中将模板前缀放在构造函数和函数头之前。例如，

```
template<typename T>
Stack<T>::Stack()
{
size = 0;
}
template<typename T>
bool Stack<T>::empty()
{
return size == 0;
}
template<typename T>
T Stack<T>::peek()
{
return elements[size - 1];
}
```

还要注意，作用域解析运算符::之前的类名是Stack<T>，而不是Stack。

> **提示**
> GenericStack.h将类定义和类实现合并到一个文件中。通常，你将类定义和类实现放在两个单独的文件中。但是，对于类模板，将它们放在一起更安全，因为某些编译器无法分别编译它们。

## 清单12.5 TestGenericStack.cpp

```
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
        cout << intStack.pop() << " ";
    cout << endl;

    // Create a stack of strings
    Stack<string> stringStack;
    stringStack.push("Chicago");
    stringStack.push("Denver");
    stringStack.push("London");

    while (!stringStack.empty())
        cout << stringStack.pop() << " ";
    cout << endl;

    return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_490_0.png)

要从模板类声明一个对象，你必须为类型参数T指定一个具体类型。例如，

```
Stack<int> intStack;
```

此声明将类型参数T替换为int。因此，intStack是一个用于int值的栈。对象intStack就像任何其他对象一样。程序在intStack上调用push函数以向栈中添加十个int值（第11行），并显示栈中的元素（第13-14行）。

程序在第18行声明一个用于存储字符串的栈对象，向栈中添加三个字符串（第19-21行），并显示栈中的字符串（第24行）。请注意第9-11行的代码：

```
while (!intStack.empty())
    cout << intStack.pop() << " ";
    cout << endl;
```

以及在第23-25行：

```
while (!stringStack.empty())
    cout << stringStack.pop() << " ";
    cout << endl;
```

这两个片段几乎相同。区别在于前者操作intStack，后者操作stringStack。你可以定义一个带有栈参数的函数来显示栈中的元素。新程序如清单12.6所示。

## 清单12.6 TestGenericStackWithTemplateFunction.cpp

```
#include <iostream>
#include "string"
#include "GenericStack.h"
using namespace std;
template <typename T>
void printStack(Stack<T>& stack)
{
    while (!stack.empty())
    cout << stack.pop() << " ";
    cout << endl;
}
int main()
{
    // Create a stack of int values
    Stack<int> intStack;
    for (int i = 0; i < 10; i++)
    intStack.push(i);
    printStack(intStack);
    // Create a stack of strings
    Stack<string> stringStack;
    stringStack.push("Chicago");
    stringStack.push("Denver");
    stringStack.push("London");
    printStack(stringStack);
    return 0;
}
```

泛型类名`Stack<T>`用作`template function`（第7行）中的参数类型。

![](img/a3e51f581794c1a71fc8822a36605679_491_0.png)

**注意** C++允许你在类模板中为类型参数指定一个`default type`。例如，你可以在泛型`Stack`类中将`int`指定为默认类型，如下所示：

`template<typename T = int>
class Stack
{
...;
}`

你现在可以这样使用默认类型声明一个对象：
`Stack<> stack; // stack is a stack for int values`

默认类型只能在类模板中使用，不能在函数模板中使用。

![](img/a3e51f581794c1a71fc8822a36605679_491_1.png)

**注意** 你还可以在模板前缀中将`nontype parameters`与类型参数一起使用。例如，你可以将数组容量作为`Stack`类的参数来声明，如下所示：

```
{
...
private:
T elements[capacity];
int size;
};
```

因此，当你创建一个栈时，可以为数组指定容量。例如，
Stack<string, 500> stack;
声明一个最多可容纳500个字符串的栈。

**注意** 你可以在模板类中定义静态成员。每个模板特化都有其自己的静态数据字段副本。

**12.9** 在类定义中，你是否必须为每个函数使用模板前缀？在类实现中，你是否必须为每个函数使用模板前缀？

**12.10** 以下代码有什么问题？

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

**12.11** 以下代码有什么问题？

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

**12.12** 假设Stack类的模板前缀为
template<typename T = string>

你能使用以下内容创建一个字符串栈吗？
`Stack stack;`

## 12.5 改进Stack类

*本节实现一个动态栈类。*

![](img/a3e51f581794c1a71fc8822a36605679_493_0.png)

`Stack`类存在一个问题。栈的元素存储在固定大小为100的数组中（参见清单12.4的第16行）。因此，你不能在栈中存储超过100个元素。你可以将100改为更大的数字，但如果实际栈很小，这会浪费空间。解决这一难题的一种方法是在需要时动态分配更多内存。

`Stack<T>`类中的size属性表示栈中的元素数量。让我们添加一个名为`capacity`的新属性，它表示存储元素的数组的当前大小。`Stack<T>`的无参构造函数创建一个容量为16的数组。当你向栈中添加新元素时，如果当前容量已满，可能需要增加数组大小以存储新元素。如何增加数组容量？一旦数组声明，就无法这样做。为了绕过这一限制，你可以创建一个新的、更大的数组，将旧数组的内容复制到这个新数组中，并删除旧数组。

改进后的`Stack<T>`类如清单12.7所示。

## 清单12.7 ImprovedStack.h

```cpp
1 #ifndef IMPROVEDSTACK_H
2 #define IMPROVEDSTACK_H
3 
4 
5 template<typename T>
6 class Stack
7 {
8 public:
9   Stack();
10  Stack(const Stack&);
11 
12  bool empty() const;
13  T peek() const;
14  void push(T value);
15  T pop();
16  int getSize() const;
17 
18 private:
19   T* elements;
20  int size;
21  int capacity;
22  void ensureCapacity();
23 };
24 
25 template<typename T>
26 Stack<T>::Stack(): size(0), capacity(16)
27 {
28   elements = new T[capacity];
29 }
30 
31 template<typename T>
32 Stack<T>::Stack(const Stack& stack)
33   elements = new T[stack.capacity];
```

