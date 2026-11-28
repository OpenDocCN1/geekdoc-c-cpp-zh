

![](img/ddddba3d039d43c8e99a6f6b423dd855_219_0.png)

## 错误处理与异常

### 简而言之

-   异常是 C# 内置的错误处理机制。
-   异常把关于某个问题的信息打包进一个对象中。它们由发现该问题的方法“抛出”。异常会沿调用栈向上传递，直到被某处处理，或者到达调用栈顶部时仍未处理，从而终止程序。
-   如果你知道正在运行的代码有可能引发问题，就用 **try-catch 块**把它包起来，并把异常类型放在 **catch** 块的括号中：`try { /* exception thrown here? */ } catch(Exception e) { /* handle problem here */}`
-   你可以捕获 `Exception` 或任何派生自 `Exception` 的类型（例如 `FormatException`）。捕获更具体的类型只会捕获该类型的错误，让其他错误在别处得到处理。
-   你可以把多个 catch 块串联起来，从最具体的异常类型到最不具体的异常类型：`try { } catch(FormatException e) { /* handle format errors here */ } catch(Exception e) { /* handle all other errors here */}`
-   你可以通过派生自 `Exception` 类来创建自己的异常类型。
-   如果你的代码发现了问题，可以用 **throw** 关键字发起一个异常：`throw new Exception("An error has occurred.");`
-   异常筛选器允许你仅在满足特定条件时捕获异常，让其他异常继续传递给另一个 catch 子句：`catch(Exception e) if(e.Message == "Message")`

到目前为止，本书一直在假装我们程序中的一切都按计划进行。但现实中从来不会这样。有时一个方法正在运行，试图完成它的工作，却发现出了严重的问题。

举个例子，回想第 15 章，我们看过一个方法，它的设计目的是从用户那里获取一个 1 到 10 之间的数字。那个最初版本的代码如下：

```
static int GetNumberFromUser()
{
 int usersNumber = 0;
 while(usersNumber < 1 || usersNumber > 10)
 {
 Console.Write("Enter a number between 1 and 10: ");
 string usersResponse = Console.ReadLine();
 usersNumber = Convert.ToInt32(usersResponse);
 }
 return usersNumber;
}
```

只要用户输入的是数字，这段代码就能完美运行。但如果他们输入的是“asdf”呢？
当我们执行到调用 Convert.ToInt32 的地方时，一切就崩溃了。我们要求它做一件违背常规的事情：把与数字毫无关系的文本转换成数字。毫不意外，Convert.ToInt32 会在这项任务上失败。如果我们找不到成功处理这个错误的方法，它最终会拖垮整个应用程序。

C# 提供了一种强大的方式来捕获或“抓住”这些错误，并从中优雅地恢复。C# 使用一种称为异常处理的方法。它与许多其他语言（如 C++、Java 和 VB.NET）类似。

## 异常处理是如何工作的

当错误发生时，发现问题的代码会把它所知道的关于该问题的所有信息打包进一个称为异常的特殊对象中。这些异常要么是 Exception 类的实例，要么是派生自 Exception 类的类的实例。

由于发现错误的方法并不知道如何从中恢复（否则它就会自己处理，而无需创建异常），它会拿这个 Exception 对象并把它抛给调用它的方法，希望那个方法知道如何解决该问题。当这种情况发生时，重要的是要明白：一旦异常被抛出，该方法的其余部分将不会执行。

但愿调用方法知道当这个特定问题发生时该做什么。如果它知道，它就会捕获该异常，并找到从问题中恢复的方法。如果这个方法无法提供解决方案，异常就会冒泡到下一个方法，沿调用栈越传越高。

如果异常一路传回到调用栈的顶部（通常是 Main 方法）而始终没有被捕获和处理，程序就会崩溃并终止。这称为未处理异常。显然，你要尽可能避免未处理异常，但从实际角度来看，有些异常不可避免地会被遗漏。

在调试模式下，Visual Studio 会在最后一刻拦截这些未处理异常。这其实非常方便。最坏的情况下，这有点像尸检。你可以深入挖掘，看看问题发生时实际的条件是什么，这样你就能知道需要做出哪些更改来修复问题。在某些情况下，你甚至可以做出所需的更改，并让程序继续运行，在你的修复之后它可能会成功。这就像能在汽车仍在高速公路上飞驰时给它换掉爆胎一样。（调试是第 48 章的重点。）

在本章的其余部分，我们将看看捕获异常需要哪些 C# 代码、如何以不同方式处理不同类型的异常，以及如果你自己发现问题该如何抛出你自己的异常。最后，我们将讨论 finally 关键字，以及它与异常处理的关系。

## 捕获异常

在能够捕获异常之前，我们必须意识到它们可能发生。换句话说，我们需要知道我们正在做的事情可能引发我们可以处理并从中恢复的问题。

为了捕获异常，我们把可能有危险的代码放进一个 **try** 块中。在 **try** 块之后，我们放置一个 **catch** 块，用来指明我们能够处理的异常，以及如何解决它们。

回到我们之前从用户那里获取 1 到 10 之间数字的例子，可能出现两个潜在问题。第一，正如我们已经讨论过的，用户可能输入的是文本。第二，他们可能输入一个太大的数字，以至于实际上无法转换成能放进 **int** 的东西。

为了捕获这些错误，我们可以加入如下代码：

```csharp
static int GetNumberFromUser()
{
    int usersNumber = 0;

    while(usersNumber < 1 || usersNumber > 10)
    {
        try
        {
            Console.Write("Enter a number between 1 and 10: ");
            string usersResponse = Console.ReadLine();
            usersNumber = Convert.ToInt32(usersResponse);
        }
        catch(Exception e)
        {
            Console.WriteLine("That is not a valid number. Try again.");
        }
    }

    return usersNumber;
}
```

在 **try** 块内部，我们放入可能有危险的代码。**try** 块之后是一个 **catch** 块，如果出错，它会处理该异常。这个特定的 **catch** 块会捕获发生的任何和所有异常，因为 **catch** 块中指定的类型是 **Exception**，它充当所有异常类型的基类。一般来说，本书中的任何代码都可以放在 **try** 块或 **catch** 块中。

在这个特定的例子中，我们通过简单地告诉用户他们输入的内容没有意义来“处理”该异常。因为 **usersNumber** 变量从未被更新，它仍然是 0，**while** 循环会使执行流程绕回去，再次要求输入一个数字。

在上面的代码中，关于异常的信息被捕获到一个名为 **e**、类型为 **Exception** 的变量中。你可以根据需要在该 **catch** 块内部使用这个变量。它只是一个普通变量。

如果你实际上并没有在 catch 块中使用该变量，你其实可以省略变量名：

```csharp
try
{
    //...
}
catch(Exception) // this Exception variable has no name
{
    //...
}
```

没有名字，你实际上就无法使用该异常变量，但这样可以把名字留给其他用途，而且你不会收到编译器警告：“变量 **e** 已声明但从未使用。”

