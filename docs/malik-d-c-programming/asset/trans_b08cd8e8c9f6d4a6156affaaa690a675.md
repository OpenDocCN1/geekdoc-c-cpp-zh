

## 将栈实现为数组

由于栈的所有元素类型相同，可以使用数组来实现栈。栈的第一个元素可以放在数组的第一个位置，栈的第二个元素放在数组的第二个位置，依此类推。栈顶是最后添加到栈中的元素的索引。

在这种栈的实现中，栈元素存储在数组中，而数组是一种随机访问数据结构；也就是说，你可以直接访问数组中的任何元素。然而，根据定义，栈是一种仅在一端访问（弹出或压入）元素的数据结构——即后进先出（Last In First Out）数据结构。因此，栈元素只能通过栈顶访问，而不能通过栈底或中间访问。栈的这一特性极其重要，必须从一开始就认识到。

为了跟踪数组的栈顶位置，我们可以简单地声明另一个名为 stackTop 的变量。

下面的类 stackType 实现了抽象类 stackADT 的函数。通过使用指针，我们可以动态分配数组，因此将由用户指定数组的大小（即栈的大小）。我们假设默认栈大小为 100。因为类 stackType 有一个指针成员变量（用于存储栈元素的数组的指针），我们必须重载赋值运算符并包含拷贝构造函数和析构函数。此外，我们给出了栈的泛型定义。根据具体应用，我们可以在声明栈对象时传递栈元素类型。

```
template <class Type>
class stackType: public stackADT<Type>
{
public:
    const stackType<Type>& operator=(const stackType<Type>&);
    //Overload the assignment operator.
    void initializeStack();
    //Function to initialize the stack to an empty state.
    //Postcondition: stackTop = 0;
    bool isEmptyStack() const;
    //Function to determine whether the stack is empty.
    //Postcondition: Returns true if the stack is empty,
    //    otherwise returns false.
    bool isFullStack() const;
    //Function to determine whether the stack is full.
    //Postcondition: Returns true if the stack is full,
    //    otherwise returns false.
    void push(const Type& newItem);
    //Function to add newItem to the stack.
    //Precondition: The stack exists and is not full.
    //Postcondition: The stack is changed and newItem
    //    is added to the top of the stack.
    Type top() const;
    //Function to return the top element of the stack.
    //Precondition: The stack exists and is not empty.
    //Postcondition: If the stack is empty, the program terminates; otherwise, the top element of the stack is returned.
    //
    void pop();
    //Function to remove the top element of the stack.
    //Precondition: The stack exists and is not empty.
    //Postcondition: The stack is changed and the top element is removed from the stack.
    //
    stackType(int stackSize = 100);
    //Constructor
    //Create an array of the size stackSize to hold
    //the stack elements. The default stack size is 100.
    //Postcondition: The variable list contains the base address of the array, stackTop = 0, and maxStackSize = stackSize.
    //
    stackType(const stackType<Type>& otherStack);
    //Copy constructor
    ~stackType();
    //Destructor
    //Remove all the elements from the stack.
    //Postcondition: The array (list) holding the stack elements is deleted.
    //
private:
    int maxStackSize; //variable to store the maximum stack size
    int stackTop; //pointer to point to the top of the stack
    Type *list; //pointer to the array that holds the stack elements
    void copyStack(const stackType<Type>& otherStack);
    //Function to make a copy of otherStack.
    //Postcondition: A copy of otherStack is created and assigned to this stack.
    //
};
```

图 17-5 显示了类 stackType 的 UML 类图。

![](img/aa84ba351d82a9d82a66bc1df372151c_1222_0.png)

图 17-5 类 stackType 的 UML 类图

> 注意
> 因为 C++ 数组从索引 0 开始，我们需要区分 stackTop 的值和 stackTop 指示的数组位置。如果 stackTop 为 0，则栈为空；如果 stackTop 非零，则栈非空，栈顶元素由 stackTop - 1 给出。
> 
> 请注意，函数 copyStack 包含为私有成员。这是因为我们只想使用此函数来实现拷贝构造函数和重载的赋值运算符。要将一个栈复制到另一个栈，程序可以使用赋值运算符。

图 17-6 显示了这种数据结构，其中 stack 是 stackType 类型的对象。请注意，stackTop 可以从 0 到 maxStackSize。如果 stackTop 非零，则 stackTop - 1 是栈中栈顶元素的索引。假设 maxStackSize = 100。

![](img/aa84ba351d82a9d82a66bc1df372151c_1223_0.png)

图 17-6 栈示例

请注意，指针 list 包含数组（存储栈元素）的基地址——即第一个数组元素的地址。接下来，我们讨论如何实现类 stackType 的成员函数。

### 初始化栈

让我们考虑 initializeStack 操作。因为 stackTop 的值指示栈是否为空，我们可以简单地将 stackTop 设置为 0 来初始化栈（参见图 17-7）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1223_1.png)

图 17-7 空栈

函数 initializeStack 的定义如下：

```
template <class Type>
void stackType<Type>::initializeStack()
{
    stackTop = 0;
} //end initializeStack
```

### 空栈

我们已经看到，stackTop 的值指示栈是否为空。如果 stackTop 为 0，则栈为空；否则，栈不为空。函数 isEmptyStack 的定义如下：

```
template <class Type>
bool stackType<Type>::isEmptyStack() const
{
    return (stackTop == 0);
} //end isEmptyStack
```

### 满栈

接下来，我们考虑 isFullStack 操作。由此可见，如果 stackTop 等于 maxStackSize，则栈已满。函数 isFullStack 的定义如下：

```
template <class Type>
bool stackType<Type>::isFullStack() const
{
    return (stackTop == maxStackSize);
} //end isFullStack
```

### 压入

向栈中添加（或压入）一个元素是一个两步过程。请记住，stackTop 的值指示栈中元素的数量，而 stackTop - 1 给出栈顶元素的位置。因此，push 操作如下：

- 1. 将 newItem 存储在 stackTop 指示的数组元素中。
- 2. 递增 stackTop。

图 17-8 和 17-9 说明了 push 操作。

假设在 push 操作之前，栈如图 17-8 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1225_0.png)

图 17-8 压入 y 之前的栈

假设 newItem 是 'y'。执行 push 操作后，栈如图 17-9 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1225_1.png)

图 17-9 压入 y 之后的栈

使用前面的算法，函数 push 的定义如下：

```
template <class Type>
void stackType<Type>::push(const Type& newItem)
{
    if (!isFullStack())
    {
        list[stackTop] = newItem; //add newItem to the
        //top of the stack
        stackTop++; //increment stackTop
    }
    else
        cout << "Cannot add to a full stack." << endl;
}//end push
```

如果我们尝试向已满的栈添加新项目，则产生的情况称为**上溢**。对上溢的错误检查可以用不同的方式处理。一种方法如前面所示。或者，我们可以在调用函数 push 之前检查上溢，如下所示（假设 stack 是 stackType 类型的对象）。

```
if (!stack.isFullStack())
    stack.push(newItem);
```

### 返回栈顶元素

top 操作返回栈的栈顶元素。其定义如下：

```
template <class Type>
Type stackType<Type>::top() const
{
    assert(stackTop != 0); //if stack is empty,
    //terminate the program
    return list[stackTop - 1]; //return the element of the
    //stack indicated by
    //stackTop - 1
}//end top
```

### 弹出

要从栈中移除（或弹出）一个元素，我们只需将 stackTop 减 1。

图 17-10 和 17-11 说明了 pop 操作。

假设在 pop 操作之前，栈如图 17-10 所示。

