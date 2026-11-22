

| | | 属性。 |
|---|---|---|
| 22. | 为什么属性不能像对象字段一样按引用传递给方法？ | 只有变量引用可以按引用传递；属性实际上是方法，因此不能按引用传递。 |
| 23. | 什么时候会选择使用方法来访问字段数据，而不是使用 getter/setter 方法？ | 当属性的访问时间不确定时，你会使用方法。例如，如果被访问的数据涉及访问远程数据库，这种访问显然比访问内存中的变量具有更高的延迟，那么使用方法会更好，因为属性从外观上被假定为其数据直接访问的字段。 |
| 24. | 什么是抽象属性？ | 抽象属性是不实现属性访问器，而将其留给子类实现的属性。抽象属性仅出现在抽象类中。 |
| E1 | 重写类章节中的类 Shape，为 Area 使用抽象属性，并在子类中重写它。 | |

## 第 31 章 委托

委托的概念在 C# 中很重要，因为它便于将方法作为参数传递给其他方法，这一功能可以提高代码效率。委托还便于方法链。

本章的练习确保你对该主题有清晰的理解。

- 1. 什么是委托？举例帮助理解委托是什么以及它如何工作。

用最简单的话来说，它可以用这一行解释：委托是封装方法的对象。

委托对象是基于内置 System.Delegate 类的程序员定义类型（称为委托类型）的实例。委托类型的定义方式与方法声明类似。委托类型的实例是对象（委托对象），它们封装方法，从而使你能够像参数一样传递和使用方法。

委托对象还支持方法链，即单个委托可以配置为封装多个方法（这是通过 System.Delegate 类实际上重载了加法和减法运算符实现的），从而让你只需调用委托即可按顺序触发多个方法。

我们通过下面的示例来说明。

我们有两个方法，printFactorial 和 printCubed，其方法声明如下：

```
public void printFactorial(int x);
public void printCubed(int x);
```

请注意，它们都有相同的输入参数（一个 int），并且都有相同的返回类型（在此情况下为 void）。我们将很快将这些方法应用于委托。

### 步骤 1：声明委托类型
我们按如下方式声明委托类型：

```
public delegate void delegateNumberFunctions(int);
```

这只是“委托类型”定义。我们将这个特定的委托类型命名为 delegateNumberFunctions。从定义可以看出，该委托类型可以代替接受一个 int 并返回 void 的方法。

### 步骤 2：实例化委托对象/实例
现在我们有了委托类型，按如下方式“实例化”一个委托：

```
delegateNumberFunctions del01;
```

我们现在有一个委托对象 del01，它是委托类型 delegateNumberFunctions 的实例。

### 步骤 3：将方法分配给委托
我们现在将方法分配给这个委托对象。

```
del01 = printFactorial; // we assign the method printFactorial to the delegate object
del01+= printCubed; // we assigned another method to del01, so it will run the methods
                   // printFactorial and printCubed in the order in which they were
                   // assigned to the delegate. Adding more than one method to a delegate
                   // instance is called delegate chaining; the delegate object is then called a
                   // multi-cast delegate.
```

### 步骤 4：使用/运行委托对象
例如，如果我们运行以下代码行：

```
del01(3);
```

发生的情况是，分配给委托对象的方法 printFactorial(3) 和 printCubed(3) 按其分配给 del01 的顺序被调用。

### 委托的修改：移除方法

如果我们运行以下代码行：del01 = del01 - printCubed；它将从 del01 中移除原本会运行的方法 printCubed。如果我们随后运行以下代码行：del01(3)；则只会调用方法 printFactorial(3)，因为我们刚刚从 del01 可以运行的方法列表中移除了 printCubed。

注意：在我们之前的示例中，我们指出我们的委托类型可以代替接受一个 int 并返回 void 的方法。然而，通过协变特性，委托可以代替声明返回类型的子类作为返回类型。通过逆变特性，委托可以代替定义参数的父类作为参数类型。协变和逆变超出了本书的范围。

- 2. 解释委托链概念的含义。

委托链是指委托对象可以被分配多个方法的功能。当调用委托对象时，方法会按照它们被分配给委托对象的顺序运行。

实现这种链接的方式只是使用加法运算符（+）（参见前一个练习中的示例）。

如果希望从链中移除任何方法，则只需在委托对象上使用减法运算符（-）来移除该方法（参见前一个练习答案中的示例）。

当我们为委托链接方法时，该委托称为多播委托。

- 3. 当我们有一个带有一组链式方法的委托，每个方法都返回一个值时，运行委托时返回的值是什么？

链中最后一个运行的方法的返回值即为委托返回的值。

- 4. 创建一个声明为 float Add2Ints(int a, int b); 的方法，它返回一个 float，即传递给它的两个整数相加的结果。该方法还应打印语句 "The sum is <result>"。

从 Main 中为值 9 和 10 调用此方法，通过委托调用该方法。打印委托的返回值。

```
using System;

namespace practiceYourCSharp
{
    class Program
    {
        public static float Add2Ints(int a, int b)
        {
            Console.WriteLine("The sum is {0}", (a + b));
            return(a + b);
        }

        public delegate float delNumberOperations(int x, int y); // delegate type definition

        static void Main(string[] args)
        {
            delNumberOperations del01; // Declare the delegate object
            del01 = Program.Add2Ints; // Assign the method to the delegate

            // Now test it
            Console.WriteLine(del01(9, 10));
            Console.ReadKey();
        }
    }
}
```

- 5. 扩展前一个练习的解决方案以支持以下两个新方法：
  1. float Mult2Ints(int, int); 它将传递给它的数字相乘，然后打印语句 "The multiplication is <result>"，并以 float 形式返回结果。
  2. float div2Ints(int, int); 它将传递给它的第一个数字除以第二个数字（浮点除法），打印语句 "The division is <result>"，并以 float 形式返回计算结果。

使用单个委托对象，从 Main 方法为数字对 7 和 9 依次调用这三个方法。让 Main 打印被调用委托实例返回的值。

```
using System;

namespace practiceYourCSharp
{
    class Program
    {
        public static float Add2Ints(int a, int b)
        {
            Console.WriteLine("The sum is {0}", (a + b));
            return (a + b);
        }
        public static float Mult2Ints(int a, int b)
        {
            Console.WriteLine("The multiplication is {0}", (a * b));
            return (a * b);
        }
        public static float Div2Ints(int a, int b)
        {
            Console.WriteLine("The division is {0}", ((float)a / (float)b));
            return (a / b);
        }
        public delegate float delNumberOperations(int x, int y);
        static void Main(string[] args)
        {
            delNumberOperations del01; // Declare the delegate object
            del01 = Program.Add2Ints; // chain the methods
            del01 += Program.Mult2Ints;
            del01 += Program.Div2Ints;
            // now test it out.
            Console.WriteLine(del01(7, 9));
            Console.ReadKey();
        }
    }
}
```

注意：观察委托本身的返回值是它调用的最后一个方法 Div2Ints 的返回值。

- 6. 我们有以下类：

```
public class Person
{
    public string Name;
    public Person(string Name) { this.Name=Name;}
    public static void Hotwater() { Console.WriteLine(" hot water");}
    public static void Teabag() { Console.WriteLine(" tea bag"); }
    public static void Sugar() { Console.WriteLine(" sugar");}
    public static void Milk() { Console.WriteLine(" milk");}
    public delegate void del01(); // This is the delegate type declaration
    public del01 teaMakingOrder; // This is an instance of the delegate type in question
}

