

## 避免“宝可梦”异常处理

有时，很诱人用这种方式来处理任何可能的错误：

```
catch (Exception) { Console.WriteLine("Something went wrong."); }
```

有些程序员称这为“宝可梦”异常处理。使用 **catch (Exception)** 会捕获每一个可能的异常，没有……嗯……例外。这让人想起游戏《宝可梦》中的口号，“抓个全都要！”

将所有情况一视同仁的问题在于，这往往过于笼统。“出了点问题”是一条糟糕的错误消息。无论是由人还是代码来解决，错误的补救措施对于所有可能的错误都很少相同。

当然，有时这确实是唯一合理的做法。有些人会在整个程序周围包裹一个 **catch (Exception)** 块，以便在程序濒临崩溃时捕获任何未处理的异常，从而生成错误报告或类似内容。但让程序尝试恢复往往很危险，因为我们无法保证异常发生时程序的状态。因此，请谨慎使用“宝可梦”异常处理，一般来说，之后让程序崩溃。

## 避免“吞掉”异常

这样的 **catch** 块通常是不好的：

```
catch (SomeExceptionType) { }
```

这样的空处理程序被称为“吞掉异常”、“吞掉错误”或“静默失败”。正确的异常处理很少需要什么都不做。空的 catch 块几乎总是代表一个偷懒的程序员。

问题是发生了错误，却没有采取任何措施来解决它。这可能会让程序处于一种奇怪或不一致的状态——一种程序不应该运行的状态。

当与前一项结合时，“吞掉异常”尤其糟糕：**catch (Exception) { }**。在这里，每一个错误都会被捕获并直接扔进垃圾通道。

## 尽可能避免抛出异常

异常是一个有用的工具，但你不应该抛出不需要抛出的异常。如果简单的逻辑就足够，就避免使用异常。下面的例子虽然简单化，但具有说明性：

```
try
{
    Console.WriteLine("Name an animal.");
    string animal = Console.ReadLine();
    if (animal == "snake") throw new Exception();
}
catch (Exception)
{
    Console.WriteLine("Snakes. Why did it have to be snakes?");
}
```

与其那样做，不如直接这样做：

```
Console.WriteLine("Name an animal.");
string animal = Console.ReadLine();
if (animal == "snake") Console.WriteLine("Why did it have to be snakes?");
```

结果是一样的，但代码更简洁。如果你可以使用 `if` 语句、循环等逻辑，那些通常是更好的方法。

## 带着盾牌回来，或者躺在盾牌上

在古希腊，士兵出征时会被告知“带着盾牌回来，或者躺在盾牌上”。带着盾牌回来意味着赢得战斗。躺在盾牌上回来意味着光荣战死，并被抬回家乡。放弃职责的人会逃离战场，在过程中丢下沉重的盾牌，活着回家却没有盾牌。至少故事是这样说的。抛开军事战略不谈，这是异常处理的一条好准则。当一个方法运行时，它要么完成工作并正常结束，要么通过抛出异常光荣地失败，但要让事物保持在开始时的状态。它不应该半途而废，让事情部分更改、部分未更改。

`finally` 块通常是确保你能回到初始状态的最佳工具。

如果无法将事物恢复到开始时的原始状态，你至少应该将其置于一个自洽的状态。为了说明这一点，请考虑这个人为构造的场景。你有一个变量，预期它是偶数，但必须递增两次，并在更改过程中可能抛出异常：

```
_evenNumber++;
MaybeThrowException();
_evenNumber++;
```

如果 `_evenNumber` 是 4 且一切顺利，之后它会变成 6。如果抛出异常，那么使用“带着盾牌回来，或者躺在盾牌上”规则（也称为*强异常保证*），你应该将 `_evenNumber` 恢复为 4。在这种情况下，这需要额外的记账：

```
int startingValue = _evenNumber;
try
{
	_evenNumber++;
	MaybeThrowException();
	_evenNumber++;
}
finally
{
	if (_evenNumber % 2 != 0) _evenNumber = startingValue;
}
```

如果不可能，我们就不应该让 `_evenNumber` 保持为 5，这是一个奇数，违背了异常处理原则。在 `finally` 块中将 `_evenNumber` 设置为 0，至少能让程序处于“正确”的状态。

```
try
{
	_evenNumber++;
	MaybeThrowException();
	_evenNumber++;
}
finally
{
	if (_evenNumber % 2 != 0) _evenNumber = 0;
}
```

## 高级异常处理

在本节中，我们将探讨异常处理的几个更高级的方面。这些都是使用频率相当高的基本功能。

![](img/9ce8c0e963fe8294e46e67b61b01d03b_307_0.png)

### 堆栈跟踪

每个异常一旦被抛出，就包含一个堆栈跟踪。堆栈跟踪描述了当前栈上的方法，从程序入口点到异常的发生位置。考虑这个简单的程序：

```
void DoStuff();
void DoMoreStuff() => DoStuff();
void DoStuff() => throw new Exception("Something terrible happened.");
```

Main 方法调用 DoStuff，DoStuff 调用 DoMoreStuff，DoMoreStuff 抛出异常。这个异常的堆栈跟踪显示异常发生在 DoMoreStuff 中，由 DoStuff 调用，由 Main 调用。

每个异常都有一个 StackTrace 属性，你可以用它来查看这个堆栈跟踪。但是，Exception 重写了 ToString 来包含它。像 Console.WriteLine(e) 这样做是查看它的简单方法。为了说明，我们可以将 DoStuff 包装在 try/catch 块中，并使用控制台窗口显示异常：

```
try { DoStuff(); }
catch (Exception e) { Console.WriteLine(e); }
```

运行此代码会显示以下内容：

```
System.Exception: Something terrible happened.
at Program.<Main>$__g__DoMoreStuff|0_0() in C:\some\path\Program.cs:line 14
at Program.<Main>$__g__DoStuff|0_0() in C:\some\path\Program.cs:line 12
at Program.<Main>(String[] args) in C:\some\path\Program.cs:line 7
```

这会给你异常类型和消息，后跟堆栈跟踪。栈中的每个元素都会出现，显示方法签名、文件路径，甚至行号！

这个特定的堆栈跟踪虽然简短，但比大多数都更难看。编译器将你的主方法命名为 <Main>$，而像 DoStuff 和 DoMoreStuff 这样的局部函数总会以奇怪的最终名称结尾。你大多数看到的堆栈跟踪不会这么陌生。

堆栈跟踪可以帮助你了解发生了什么以及哪里出了问题。话虽如此，如果你从 Visual Studio（或其他 IDE）运行程序，调试器也可以显示这些信息和更多内容。有关更多信息，请参见 Bonus Level C。

### 重新抛出异常

捕获异常后，你有时会发现自己终究无法处理该异常，需要让它继续沿调用栈向上传播。一种简单的方法是再次抛出它：

```
try { DoStuff(); }
catch (Exception e)
{
    Console.WriteLine(e);
    throw e;
}
```

这里有个问题。异常的堆栈跟踪是在抛出时更新，而不是在创建时。这意味着当你像上面那样抛出异常时，堆栈跟踪会变为这个 catch 块中的新位置，丢失有用信息。有时这是可取的。大多数时候不是。还有另一种选择：

```
try { DoStuff(); }
catch (Exception e)
{
    Console.WriteLine(e);
    throw;
}
```

裸 `throw;` 语句会重新抛出捕获的异常，而不修改其原始堆栈跟踪。这使得让捕获的异常继续寻找处理程序变得容易。

也许重新抛出异常更有用的情况是，在不处理或解决异常的情况下为其注入一些逻辑。上面的代码正是如此，它在异常发生时记录（到控制台窗口）异常，而不阻止崩溃。

### 内部异常

有时，当你捕获异常时，你想用另一个异常来替换它。当某个低级组件行为不当时，你想将其转换为一组指示更高级别问题的异常类型，这种情况尤其常见。当然，你可以捕获低级异常，然后抛出一个新异常：

```
try { DoStuff(); }
catch (FormatException e)
{
    throw new InvalidDataException("The data must be formatted correctly.");
}
catch (NullReferenceException e)
{
    throw new InvalidDataException("The data is missing.");
}
```

与重新抛出异常一样，这在过程中会丢失信息。每个异常都有一个名为 **InnerException** 的属性，可以存储可能是根本原因的另一个异常。

大多数异常类允许你创建无参数的新实例（`new Exception()`）、带单个消息参数的新实例（`new Exception("Oops")`），或带消息和内部异常的新实例（`new Exception("Oops", otherException)`）。这个内部异常允许你在创建新异常时提供根本原因，从而保留根本原因。当你创建新异常类型时，应该在新类中制作类似的构造函数，以允许该模式继续。

### 异常筛选器

大多数时候，你仅根据异常的类型来决定是否处理异常。如果你需要更多细微差别，可以使用异常筛选器。异常筛选器是一个简单的 `bool` 表达式，必须为真，`catch` 块才会被选中。筛选器允许你

