
并将异常捕获分离到不同的函数中。在大多数情况下，您应将任何 throw 语句包含在函数定义中，在该函数的异常规范中列出异常，并将 catch 子句放在另一个函数中。因此，try-throw-catch 三元组的推荐用法如下所示：

```cpp
void functionA() throw (MyException)
{
    .
    .
    .
    throw MyException("Maybe an argument");
    .
    .
    .
}
```

然后，在另一个函数中（也许甚至在另一个文件中的另一个函数中），您有

```cpp
void functionB()
{
    .
    .
    .
    try
    {
        .
        .
        .
        functionA();
        .
        .
        .
    }
    catch(MyException e)
    {
        <Handle exception.>
        .
        .
        .
    }
}
```

此外，即使是这种 throw 语句的用法也应仅限于无法避免的情况。如果您可以用其他方式轻松处理问题，则不要抛出异常。将 throw 语句保留给那些异常情况的处理方式取决于函数的使用方式和位置的情况。如果异常情况的处理方式取决于函数的调用方式和位置，那么

## 何时抛出异常

在大多数情况下，throw 语句应在函数内部使用，并在函数的异常规范中列出。此外，它们应仅限于那些异常情况的处理方式取决于函数的使用方式和位置的情况。如果异常情况的处理方式取决于函数的调用方式和位置，那么最好的做法是让调用函数的程序员来处理异常。在所有其他情况下，几乎总是应避免抛出异常。

最好的做法是让调用函数的程序员来处理异常。在所有其他情况下，几乎总是应避免抛出异常。

## 陷阱：未捕获的异常

您的代码抛出的每个异常都应该在代码的某个位置被捕获。如果抛出了异常但未在任何地方捕获，您的程序将结束。

## 陷阱：嵌套的 try-catch 块

您可以将 try 块及其后的 catch 块放在较大的 try 块或较大的 catch 块内。在极少数情况下，这可能有用，但如果您有此想法，应该怀疑是否有更好的方式来组织程序。几乎总是更好的做法是将内部 try-catch 块放在函数定义中，并在外部 try 或 catch 块中放置对该函数的调用（或者干脆完全消除一个或多个 try 块）。

如果您将 try 块及其后的 catch 块放在较大的 try 块内，并且在内部 try 块中抛出了异常但未在内部 try-catch 块中捕获，则该异常会被抛到外部 try 块进行处理，并可能在那里被捕获。

## 陷阱：过度使用异常

异常允许您编写控制流程如此复杂的程序，以至于几乎不可能理解该程序。而且，这样做并不困难。抛出异常允许您将控制流程从程序的任何位置转移到程序中的几乎任何其他位置。在编程早期，这种不受限制的控制流程是通过名为 goto 的结构来实现的。编程专家现在一致认为，这种不受限制的控制流程是非常糟糕的编程风格。异常允许您回到那些不受限制的控制流程的糟糕旧时代。异常应谨慎使用，并且仅以特定方式使用。一个好规则如下：如果您想添加 throw 语句，那么请考虑如何在没有此 throw 语句的情况下编写程序或类定义。如果您想到一种能产生合理代码的替代方案，那么您可能不想包含该 throw 语句。

### 异常类层次结构

定义异常类层次结构非常有用。例如，您可能有一个 ArithmeticError 异常类，然后定义一个名为 DivideByZeroError 的异常类，它是 ArithmeticError 的派生类。由于 DivideByZeroError 是 ArithmeticError，每个针对 ArithmeticError 的 catch 块都会捕获 DivideByZeroError。如果您在异常规范中列出 ArithmeticError，那么实际上您也将 DivideByZeroError 添加到了异常规范中，无论您是否在异常规范中按名称列出 DivideByZeroError。

![](img/c90b04008604404dac5baf37159858ca_948_0.png)

### 测试可用内存

在第 13 章中，我们使用如下代码创建了新的动态变量：

```cpp
struct Node
{
   int data;
   Node *link;
};
typedef Node* NodePtr;
...
NodePtr pointer = new Node;
```

只要有足够的内存来创建新节点，这就能正常工作。但是，如果内存不足会发生什么？如果没有足够的内存来创建节点，则会抛出 bad_alloc 异常。bad_alloc 类型是 C++ 语言的一部分。您不需要定义它。由于 new 在没有足够内存来创建节点时会抛出 bad_alloc 异常，您可以按以下方式检查内存是否耗尽：

```cpp
try
{
   NodePtr pointer = new Node;
}
catch (bad_alloc)
{
    cout << "Ran out of memory!";
}
```

当然，您除了仅仅给出警告消息之外，还可以做其他事情，但您将做什么的细节将取决于您的特定编程任务。

## 重新抛出异常

在 catch 块中抛出异常是合法的。在极少数情况下，您可能希望捕获异常，然后根据详细情况决定抛出相同的或不同的异常，以便在异常处理块链中更上层进行处理。

## 自测练习

- 10. 如果异常从未被捕获，会发生什么？
- 11. 您可以将 try 块嵌套在另一个 try 块内吗？

## 章节摘要

- 异常处理允许您分别设计和编写程序的正常情况以及处理异常情况的代码。
- 异常可以在 try 块中抛出。或者，异常可以在不包含 try 块（或不包含用于捕获该类型异常的 catch 块）的函数定义中抛出。在这种情况下，可以将对该函数的调用放在 try 块中。
- 异常在 catch 块中被捕获。
- try 块后面可以跟多个 catch 块。在这种情况下，始终应将更具体异常类的 catch 块列在更通用异常类的 catch 块之前。
- 不要过度使用异常。

## 自测练习答案

- 1. 进入 try 块。
  抛出异常，wait_time 等于 46
  catch 块之后。

- 2. 进入 try 块。
  离开 try 块。
  catch 块之后。

- 3. throw wait_time;

请注意，以下是一个 *if* 语句，而不是 *throw* 语句，尽管它包含一个 *throw* 语句：

```cpp
if (wait_time > 30)
throw wait_time;
```

- 4. 当执行 *throw* 语句时，封闭的 *try* 块即结束。*try* 块中的其他语句都不会执行，控制权将传递给随后的 *catch* 块。当我们说控制权传递给随后的 *catch* 块时，我们的意思是抛出的值将被代入 *catch* 块的参数（如果有），并执行 *catch* 块中的代码。

```cpp
try
{
    cout << "Try block entered.";
    if (wait_time > 30)
        throw (wait_time);
    cout << "Leaving try block.";
}
```

```cpp
catch(int thrown_value)
{
    cout << "Exception thrown with\n"
    << "wait_time equal to " << thrown_value << endl;
}
```

- 7. thrown_value 是 *catch* 块的参数。

- 8. 正在尝试。
启动 sample_function。
正在捕获。
程序结束。

- 9. 正在尝试。
启动 sample_function。
调用后正在尝试。
程序结束。

- 10. 如果异常未在任何地方被捕获，则您的程序将结束。

- 11. 是的，您可以在另一个较大的 *try* 块内包含 *try* 块及其对应的 *catch* 块。但是，将内部 *try* 和 *catch* 块放在函数定义中，并在较大的 *try* 块中放置对该函数的调用可能更好。
