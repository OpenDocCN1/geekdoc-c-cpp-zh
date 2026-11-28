

我们可以看到，在方法体中，我们有一个简单的 for 循环。之前编写的任何代码都可以放入方法中，包括循环、if 语句、数学运算和变量声明。

还值得一提的是，类中方法的排列顺序无关紧要。在上面的示例中，我们本可以把 CountToTen 放在 Main 之上，也不会有什么区别。C# 编译器足够智能，可以扫描你的文件并找出其中存在的所有方法。（对于有 C 或 C++ 背景的人来说，这是一个重大变化。你不再需要制作函数原型或任何类似的东西。）

## 调用方法

现在我们已经创建了方法，想要能够使用它。做这件事真的很容易。在你的 Main 方法中，执行以下操作：

```
CountToTen();
```

这样你的完整代码看起来就像这样：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Methods
{
    public class Program
    {
        static void Main(string[] args)
        {
            CountToTen();
        }

        static void CountToTen()
        {
            for (int index = 1; index <= 10; index++)
            Console.WriteLine(index);
        }
    }
}
```

现在你可以运行你的程序（它会自动从 Main 方法开始），并看到它会跳转到 CountToTen 方法并执行其中的所有内容。当它到达方法末尾时，会返回到调用它的地方。所以看看这段代码：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Methods
{
    public class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("I'm about to go into a method.");
            DoSomethingAwesome();

            Console.WriteLine("I'm back from the method.");
        }

        static void DoSomethingAwesome()
        {
            Console.WriteLine("I'm inside of a method!  Awesome!");
        }
    }
}
```

这将产生以下输出：

```
I'm about to go into a method.
I'm inside of a method!  Awesome!
I'm back from the method.
```

还值得一提的是，你可以从任何其他方法内部调用方法，所以你可以在程序中随意创建和调用方法。（事实上，这基本上就是软件工程的全部！以一种尽量减少混乱的方式创建和调用方法！）

## 从方法返回内容

方法是为执行某个特定任务而创建的。通常，该任务涉及弄清楚某些东西，我们想要知道结果。方法可以选择返回某些东西。（它们真慷慨！）这被称为 *返回* 某些东西。（即使它不返回任何东西，就像我们刚才写的第一个方法，人们仍然会谈论“从方法返回”。）

到目前为止，我们所看过的所有方法都没有返回任何东西。如果你回头看，会发现我们在创建方法时一直在方法名之前放置 **void** 关键字。这意味着该方法不返回任何东西。通过更改这一点，我们的方法可以返回某些东西。要做到这一点，我们只需将 **void** 关键字替换为不同的类型，例如 **int**、**float** 或 **string**。这样我们的方法就可以（并且必须）返回该特定类型的值。

在方法内部，我们使用 **return** 关键字来返回特定值。其后跟随我们想要返回的值。返回值的一个非常简单的示例如下：

```
static float GetRandomNumber()
{
    return 4.385f;  //  Obviously very random.
}
```

你可以看到，我们首先声明返回类型（本例中为 **float**，意味着我们将返回 **float** 类型的内容），并在方法内部简单地使用 **return** 关键字，以及我们想要返回的实际值。显然，这不是一个非常有用的示例，但它说明了问题。

让我们继续看一个更复杂的示例。迄今为止在这本书中，我们多次做过诸如要求用户输入数字之类的事情。下面的代码创建一个方法，要求用户输入 1 到 10 之间的数字，并不断询问，直到他们终于给我们一个有效的输入。此时，我们将返回用户给出的数字。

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

如果你的方法不返回任何内容（**void**），则不需要 **return** 语句。但如果它 _确实_ 返回某些内容，则必须包含 **return** 语句。

如果方法返回某些内容，我们可以获取方法返回的值并对其做些什么，比如将其存入变量或用它进行一些数学运算。例如，下面的代码将获取 **GetNumberFromUser** 方法返回的值并将其存储在变量中：

```
int usersNumber = GetNumberFromUser();
```

这看起来有点眼熟吗？应该是的。我们一直都在做这样的事情！不过现在我们终于明白了发生了什么。例如，当我们写下 **string usersResponse = Console.ReadLine();** 这样的内容时，我们只是在调用属于 **Console** 类的方法（**ReadLine**）并获取它返回的值！

虽然 **return** 语句通常是方法中的最后一行，但不一定非要如此。例如，你可以在方法中间放置一个 **if** 语句，仅在满足特定条件时才从方法返回一个值：

```
static int CalculatePlayerScore()
{
    int livesLeft = 3;
    int underlingsDestroyed = 17;
    int minionsDestroyed = 4;
    int bossesDestroyed = 1;

    // If the player is out of lives, they lose all of their points.
    if(livesLeft == 0)
        return 0;

    // Otherwise, the player gets 10 points for every underling destroyed, 100 points
    // for every minion destroyed, and 1000 points for every boss destroyed.
    return underlingsDestroyed * 10 +
           minionsDestroyed * 100 +
           bossesDestroyed * 1000;
}
```

如果你的方法的返回类型是 **void**，虽然你不 _需要_ 任何地方的 **return** 关键字，但你可以随意将其单独放在任何位置（因为你没有返回任何内容），如下所示：

```
static void DoSomething()
{
    int aNumber = 1;

    if (aNumber == 2)
        return;

    Console.WriteLine("This only gets printed if the 'return' statement wasn't executed.");
}
```

请注意，一旦遇到 **return** 语句，执行流程会 *立即* 返回到调用方法的位置——方法中不会再执行其他内容。

## 向方法传递内容

有时，我们希望方法使用某些信息来做事情。我们可以通过将希望它处理的内容放在括号内来交给方法。之前，我们创建了一个名为 **CountToTen** 的方法，它只是打印 1 到 10 的数字。我们可以创建一个替代方法，*要求*我们提供要计数的特定数字。然后该方法可以用于计数到 10、25、1000 或任何其他数字。

要做到这一点，我们需要一种方法来传递信息供方法使用。这可以通过在定义方法时在括号内放置一组变量来实现。我们修改后的 **CountToTen** 方法的版本，适用于任何数字，可能如下所示：

```
static void Count(int numberToCountTo)
{
    for(int current = 1; current <= numberToCountTo; current++)
        Console.WriteLine(current);
}
```

在定义方法的位置，你会放置变量的类型，并为其命名以在整个方法中使用。这种特定类型的变量称为 *参数*。因此，变量 **numberToCountTo** 是一个参数。

当你调用带有参数的方法时，可以通过在括号内放置值来“传入”或交给方法一个值：

```
Count(5);
Count(15);
```

这段代码结合之前的示例，首先会打印 1 到 5 的数字，然后打印 1 到 15 的数字。

## 传递多个参数

你还可以创建一个传递多个参数的方法。列出的所有参数——括号内的所有内容——称为 *参数列表*。下面的代码是将两个数字传递到 **Multiply** 方法（将它们相乘并返回结果）的简单示例：

```
static int Multiply(int a, int b)
{
    return a * b;
}
```

像这样拥有多个参数非常常见。参数数量有一个技术限制（略超过 65,500 个），但实际限制要低得多。大多数程序员在参数数量甚至还没达到 10 个之前就会开始抱怨方法的参数过多了。

