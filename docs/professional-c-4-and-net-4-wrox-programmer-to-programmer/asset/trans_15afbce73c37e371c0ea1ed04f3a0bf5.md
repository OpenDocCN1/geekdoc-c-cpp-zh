
你也可以在声明变量的同时初始化其值：

```
int i = 10;
```

如果在单个语句中声明并初始化多个变量，则所有变量的数据类型都相同：

```
int x = 10, y = 20; // x and y are both ints
```

要声明不同类型的变量，需要使用单独的语句。不能在多变量声明中分配不同的数据类型

```
int x = 10;
bool y = true; // Creates a variable that stores true or false
int x = 10, bool y = true; // This won't compile!
```

注意前面示例中的 `//` 及其后面的文本。这些是注释。`//` 字符序列告诉编译器忽略该行后面的文本，因为它是为了让人更好地理解程序，而非程序本身的一部分。我们将在本章后面进一步解释代码中的注释。

## 变量的初始化

变量初始化体现了 C# 对安全性的强调。简而言之，C# 编译器要求在引用变量进行操作之前，必须为其赋予某个初始值。大多数现代编译器会将此类违规行为标记为警告，但始终保持警惕的 C# 编译器则将此类违规行为视为错误。这可以防止你无意中从其他程序留下的内存中检索到垃圾值。

C# 有两种方法来确保变量在使用前已初始化：

- 如果类或结构体中的字段未显式初始化，则在创建时默认会被清零（类和结构体将在后面讨论）。

- 属于方法的局部变量必须在代码中使用其值的任何语句之前显式初始化。在这种情况下，初始化不必在声明变量时进行，但编译器会检查方法中的所有可能路径，如果检测到局部变量的值在初始化之前被使用的任何可能性，则会标记错误。

例如，在 C# 中不能执行以下操作：

```
public static int Main()
{
    int d;
    Console.WriteLine(d); // Can't do this! Need to initialize d before use
    return 0;
}
```

请注意，此代码片段演示了定义 Main() 使其返回 int 而不是 void。

当你尝试编译这些行时，将收到以下错误消息：

```
Use of unassigned local variable 'd'
```

考虑以下语句：

```
Something something();
```

在 C# 中，此行代码只会为 Something 对象创建一个引用，但该引用尚未实际指向任何对象。任何尝试针对该变量调用方法或属性的操作都会导致错误。

在 C# 中实例化引用对象需要使用 new 关键字。你可以按前面示例所示创建引用，然后使用 new 关键字将引用指向在堆上分配的对象：

```
objSomething = new Something(); // This creates a Something on the heap
```

## 类型推断

类型推断使用 var 关键字。声明变量的语法会有些许变化。编译器会根据变量的初始化值“推断”变量的类型。例如，

```
int someNumber = 0;
```

变为

```
var someNumber = 0;
```

尽管 someNumber 从未声明为 int，但编译器会推断出这一点，并且只要 someNumber 在作用域内，它就是 int。编译后，前面两条语句是等价的。

以下是一个简短的程序来演示：

```
using System;

namespace Wrox
{
    class Program
    {
        static void Main(string[] args)
        {
            var name = "Bugs Bunny";
            var age = 25;
            var isRabbit = true;

            Type nameType = name.GetType();
            Type ageType = age.GetType();
            Type isRabbitType = isRabbit.GetType();

            Console.WriteLine("name is type " + nameType.ToString());
            Console.WriteLine("age is type " + ageType.ToString());
            Console.WriteLine("isRabbit is type " + isRabbitType.ToString());
        }
    }
}
```

代码片段 Var.cs

此程序的输出为：

```
name is type System.String
age is type System.Int32
isRabbit is type System.Boolean
```

需要遵循几条规则：

- 变量必须已初始化。否则，编译器无从推断类型。
- 初始化表达式不能为 null。
- 初始化表达式必须是一个表达式。
- 除非在初始化表达式中创建新对象，否则不能将初始化表达式设置为对象。

我们将在第 3 章“对象和类型”中关于匿名类型的讨论里更详细地探讨这一点。

变量声明并推断类型后，其类型就不能更改。一旦确定，变量的类型必须遵循任何其他变量类型都要遵循的所有强类型规则。

## 变量作用域

变量的作用域是可以访问该变量的代码区域。通常，作用域由以下规则确定：

- 类的字段（也称为成员变量）在其包含类处于作用域内期间始终在作用域内。
- 局部变量在作用域内，直到闭合花括号指示其声明所在的块语句或方法结束。
- 在 for、while 或类似语句中声明的局部变量，在该循环体内处于作用域内。

### 局部变量作用域冲突

在大型程序中，为程序不同部分的不同变量使用相同的变量名称很常见。只要变量的作用域限定在程序完全不同的部分，就不会出现歧义，这是可以的。但是，请记住，同一作用域内不能两次声明同名的局部变量。例如，不能这样做：

```csharp
int x = 20;
// some more code
int x = 30;
```

考虑以下代码示例：

```csharp
using System;

namespace Wrox.ProCSharp.Basics
{
    public class ScopeTest
    {
        public static int Main()
        {
            for (int i = 0; i < 10; i++)
            {
                Console.WriteLine(i);
            } // i goes out of scope here

            // We can declare a variable named i again, because
            // there's no other variable with that name in scope

            for (int i = 9; i >= 0; i--)
            {
                Console.WriteLine(i);
            } // i goes out of scope here.

            return 0;
        }
    }
}
```

这段代码只是使用两个 for 循环打印从 0 到 9 的数字，然后再从 9 打印回 0。需要注意的是，你在同一个方法中两次声明了变量 i。你可以这样做，因为 i 在两个独立的循环中声明，因此每个 i 变量都局限于其自己的循环。

以下是另一个示例：

```
public static int Main()
{
    int j = 20;
    for (int i = 0; i < 10; i++)
    {
        int j = 30; // Can't do this—j is still in scope
        Console.WriteLine(j + i);
    }
    return 0;
}
```

如果尝试编译此代码，将收到类似以下的错误：

ScopeTest.cs(12,15): error CS0136: A local variable named 'j' cannot be declared in
this scope because it would give a different meaning to 'j', which is already used
in a 'parent or current' scope to denote something else.

之所以会发生这种情况，是因为在 for 循环开始之前定义的变量 j 在 for 循环内部仍处于作用域中，并且直到 Main() 方法执行完毕才会超出作用域。尽管第二个 j（非法的那个）在循环的作用域内，但该作用域嵌套在 Main() 方法的作用域内。编译器无法区分这两个变量，因此不允许声明第二个变量。

### 字段和局部变量的作用域冲突

但是，在某些情况下，你可以区分两个同名的标识符（尽管不是同一个完全限定名称），并且处于相同的作用域中，在这种情况下编译器允许你声明第二个变量。原因是 C# 在类型级别声明的变量（字段）和在方法内声明的变量（局部变量）之间做出了根本区别。

考虑以下代码片段：

```
using System;

namespace Wrox
{
    class ScopeTest2
    {
        static int j = 20;

        public static void Main()
        {
            int j = 30;
            Console.WriteLine(j);
            return;
        }
    }
}
```

这段代码可以编译，即使在 Main() 方法内有两个名为 j 的变量处于作用域中：一个是在类级别定义的 j，它在类被销毁之前（即 Main() 方法终止、程序结束时）都不会超出作用域；另一个是在 Main() 中定义的 j。在这种情况下，你在 Main() 方法中声明的新变量 j 隐藏了同名的类级别变量，因此运行此代码时将显示数字 30。

但是，如果你想引用类级别变量怎么办？你实际上可以使用 object.fieldname 语法从对象外部引用类或结构体的字段。在前面的示例中，你正在从静态方法访问静态字段（你将在下一节中了解这意味着什么），因此不能使用类的实例；你只需使用类名本身即可。
