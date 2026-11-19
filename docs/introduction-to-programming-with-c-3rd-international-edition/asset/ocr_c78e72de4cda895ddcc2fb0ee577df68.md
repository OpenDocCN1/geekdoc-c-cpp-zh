# LISTING 12.6 TestGenericStackWithTemplateFunction.cpp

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

![](bbox=[0.165, 0.615, 0.195, 0.645])

**Note** C++ allows you to assign a *default type* for a type parameter in a class template. For example, you may assign `int` as a default type in the generic `Stack` class as follows:
`template<typename T = int>`
`class Stack`
`{`
`...`
`};`
You can now declare an object using the default type like this:
`Stack<> stack; // stack is a stack for int values`
You can use default type only in class templates, not in function templates.

![](bbox=[0.165, 0.855, 0.195, 0.885])

**Note** You also can use *nontype parameters* along with type parameters in a template prefix. For example, you may declare the array capacity as a parameter for the `Stack` class as follows:
`template<typename T, int capacity>`
`class Stack`