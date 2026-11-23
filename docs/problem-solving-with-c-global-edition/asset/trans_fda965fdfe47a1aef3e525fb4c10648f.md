

这里，你可以把栈看作地上的一个坑。要从栈中取出某个东西，你必须先移除位于其上方的项目。因此，栈常被称为后进先出（LIFO）数据结构。栈用于许多语言处理任务。在第 14 章中，我们将讨论计算机系统如何使用栈来跟踪 C++ 函数调用。不过，在这里我们只做一个非常简单的应用。本示例的目标是向你展示如何使用链表技术来实现特定的数据结构；栈是链表使用的一个简单示例。你无需阅读第 14 章即可理解本示例。

## 编程示例 栈类

我们的 Stack 类的接口在显示 13.17 中给出。这个特定的栈用于存储 char 类型的数据。你可以定义类似的栈来存储任何其他类型的数据。你可以对栈执行两种基本操作：向栈中添加一个项目和从栈中移除一个项目。将一个项目添加到栈中称为将该项目压入栈，因此我们将执行此操作的成员函数称为

### 显示 13.17 栈类的接口文件（第 1 部分，共 2 部分）

```
1 //This is the header file stack.h. This is the interface for the class Stack,
2 //which is a class for a stack of symbols.
3 #ifndef STACK_H
4 #define STACK_H
5
6 namespace stacksavitch
7 {
8 struct StackFrame
9 {
10 char data;
11 StackFrame *link;
12 };
13
14 typedef StackFrame* StackFramePtr;
15
16 class Stack
17 {
18 public:
19 Stack( );
20 //Initializes the object to an empty stack.
21 Stack(const Stack& a_stack);
22 //Copy constructor.
23
24 ~Stack( );
25 //Destroys the stack and returns all the memory to the freestore.
```

### 显示 13.17 栈类的接口文件（第 2 部分，共 2 部分）

```
22     void push(char the_symbol);
23     //Postcondition: the_symbol has been added to the stack.
24
25     char pop( );
26     //Precondition: The stack is not empty.
27     //Returns the top symbol on the stack and removes that
28     //top symbol from the stack.
29     bool empty( ) const;
30     //Returns true if the stack is empty. Returns false otherwise.
31     private:
32     StackFramePtr top;
33     };
34     //stackswitch
35     #endif //STACK_H
```

执行此操作。从栈中移除一个项目称为将该项目弹出栈，因此我们将执行此操作的成员函数称为 pop。

push 和 pop 这两个名称源于另一种可视化栈的方式。栈类似于食堂中有时用来存放盘子的一种机制。该机制将盘子存放在台面上的一个孔中。盘子下方有一个弹簧，其张力经过调节，使得只有最上面的盘子露出台面。如果将这种机制用作栈数据结构，数据将写在盘子上（这可能违反一些卫生法规，但仍然是一个很好的类比）。要向栈中添加一个盘子，你将其放在其他盘子之上，这个新盘子的重量会压下弹簧。当你移除一个盘子时，下面的盘子会弹入视野。

显示 13.18 展示了一个简单的程序，说明了如何使用 Stack 类。该程序一次读取一个单词的一个字母，并将字母放入栈中。然后程序逐个移除字母，并写入到

### 显示 13.18 使用 Stack 类的程序（第 1 部分，共 2 部分）

```
1 //Program to demonstrate use of the Stack class.
2
3 #include <iostream>
4 #include "stack.h"
5 using namespace std;
6 using namespace stacksavitch;
7
8 int main( )
9 {
```

### 显示 13.18 使用 Stack 类的程序（第 2 部分，共 2 部分）

```
stack s;
char next, ans;
do
{
    cout << "Enter a word: ";
    cin.get(next);
    while (next != '\n')
    {
        s.push(next);
        cin.get(next);
    }
    cout << "Written backward that is: ";
    while ( ! s.empty() )
    {
        cout << s.pop();
        cout << endl;
    }
    cout << "Again?(y/n): ";
    cin >> ans;
    cin.ignore(10000, '\n');
} while (ans != 'n' && ans != 'N');
return 0;
}
```

> <cin 的 ignore 成员在第 8 章中讨论。它会丢弃当前输入行上剩余的输入，最多 10,000 个字符，或直到输入回车。它还会丢弃行末的回车 ('\n')。>

### 示例对话

```
Enter a word: straw
Written backward that is: warts
Again?(y/n): y
Enter a word: C++
Written backward that is: ++C
Again?(y/n): n
```

屏幕。因为数据从栈中移除的顺序与其进入栈的顺序相反，所以输出显示的是倒写的单词。

## 实现

如显示 13.19 所示，我们的 Stack 类被实现为一个链表，其中列表的头部充当栈的顶部。成员变量 top 是一个指向链表头部的指针。

### 显示 13.19 Stack 类的实现（第 1 部分，共 2 部分）

```
1 //This is the implementation file stack.cpp.
2 //This is the implementation of the class Stack.
3 //The interface for the class Stack is in the header file stack.h.
4 #include <iostream>
5 #include <cstddef>
6 #include "stack.h"
7 using namespace std;
8
9 namespace stacksavitch
10 {
11 //Uses cstddef:
12 Stack::Stack( ) : top(NULL)
13 {
14 //Body intentionally empty.
15 }
16
17 Stack::Stack(const Stack& a_stack)
18 <The definition of the copy constructor is Self-Test Exercise 11.>
19 Stack::~Stack( )
20 {
21 char next;
22 while ( ! empty( ))
23 next = pop( ); //pop calls delete.
24 }
25
26 //Uses cstddef:
27 bool Stack::empty( ) const
28 {
29 return ( top == NULL );
30 }
31
32 //Uses iostream:
33 char Stack::pop( )
34 {
35 if ( empty( ))
36 {
37 cout << "Error: popping an empty stack.\n";
38 exit(1);
39 }
40
```

### 显示 13.19 Stack 类的实现（第 2 部分，共 2 部分）

```
41    char result = top->data;
42
43    StackFramePtr temp_ptr;
44    temp_ptr = top;
45    top = top->link;
46
47    delete temp_ptr;
48
49    return result;
50    }
51    }//stacksavitch
```

编写成员函数 push 的定义是自测练习 10。不过，我们已经给出了此任务的算法。成员函数 push 的代码基本上与显示 13.4 中所示的函数 head_insert 相同，只是在成员函数 push 中，我们使用名为 top 的指针来代替名为 head 的指针。

空栈只是一个空链表，因此空栈通过将指针 top 设置为 NULL 来实现。一旦你意识到 NULL 表示空栈，默认构造函数和成员函数 empty 的实现就显而易见了。

拷贝构造函数的定义有点复杂，但没有使用我们尚未讨论过的任何技术。详细内容留作自测练习 11。

成员函数 pop 首先检查栈是否为空。如果栈不为空，它将继续移除栈中的顶部字符。它将局部变量 result 设置为栈顶符号。具体做法如下：

```
char result = top->data;
```

将顶部节点中的符号保存在变量 result 之后，指针 top 移动到链表上的下一个节点，从而有效地从列表中移除了顶部节点。指针 top 通过以下语句移动：

```
top = top->link;
```

但是，在移动指针 top 之前，一个名为 temp_ptr 的临时指针被定位，使其指向即将从列表中移除的节点。然后可以通过以下对 delete 的调用来移除该节点：

```
delete temp_ptr;
```

由成员函数 pop 从链表中移除的每个节点都通过对 delete 的调用来销毁。因此，析构函数需要做的就是通过对 pop 的调用来移除栈中的每个项目。每个节点的内存随后将被返回到自由存储区。

## 自测练习

- 10. 给出显示 13.17 中描述的类 Stack 的成员函数 push 的定义。

- 11. 给出显示 13.17 中描述的类 Stack 的拷贝构造函数的定义。

## 队列

栈是一种后进先出的数据结构。另一种常见的数据结构是队列，它以先进先出（FIFO）的方式处理数据。队列的行为与人们排队等待银行出纳员或其他服务完全相同。人们按照进入队列的顺序接受服务。队列的操作在显示 13.20 中图示。

队列可以用链表实现，其方式与我们对 Stack 类的实现类似。但是，队列需要在链表的头部和另一端都有一个指针，因为操作在两个位置都会发生。从链表头部移除节点比从链表另一端移除节点更容易。因此，我们的实现将从列表头部移除节点（我们现在将其称为列表的前部），并向列表的另一端添加节点，我们现在将其称为列表的后部（或队列的后部）。

> 队列
> 
> 队列是一种先进先出的数据结构；也就是说，数据项从队列中移除的顺序与它们被添加到队列中的顺序相同。

### 显示 13.20 队列

![](img/c90b04008604404dac5baf37159858ca_802_0.png)

