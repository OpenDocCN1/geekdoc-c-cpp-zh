

## 21.7 C# 6 字典初始化器和集合初始化器

C# 在集合初始化方面支持两个新功能——索引初始化器和对带有 Add 扩展方法的集合使用集合初始化器。

### C# 6 索引初始化器

在 C# 6 之前，你可以使用完全带大括号的集合初始化器来初始化字典的键值对。例如，如果你有一个名为 toolInventory 的 Dictionary<string, int>，可以按如下方式创建并初始化它：

```csharp
var toolInventory = new Dictionary<string, int>{
    {"Hammer", 13},
    {"Saw", 17},
    {"Screwdriver", 7}
};
```

这是创建字典然后使用其 Add 方法逐个添加键值对的简写形式。

C# 6 引入了索引初始化器，使你能够清晰地指示每个键值对中的键和值，如下所示：

```csharp
var toolInventory = new Dictionary<string, int>{
    ["Hammer"] = 13,
    ["Saw"] = 17,
    ["Screwdriver"] = 7
};
```

### C# 6 集合初始化器现在支持带有 Add 扩展方法的集合

在 C# 6 之前，任何定义了 Add 实例方法的集合都可以使用集合初始化器进行初始化。从 C# 6 开始，编译器也支持对任何带有 Add 扩展方法的集合使用集合初始化器。

## 21.8 委托

在第 14.3.3 节中，我们介绍了委托的概念——委托是一个持有方法引用的对象。1 你可以通过委托类型的变量调用方法——从而将执行任务的责任委托给被引用的方法。委托还允许你将方法作为参数传递给其他方法，或从其他方法接收方法。我们在 GUI 事件处理程序的上下文中介绍了委托，但它们在 .NET Framework 的许多领域都有应用。例如，在第 9 章中，我们介绍了 LINQ 查询语法。编译器将此类 LINQ 查询转换为对扩展方法的调用——其中许多扩展方法都有委托参数。图 21.6 定义并使用了一种委托类型。在第 21.11 节中，我们将在 LINQ 扩展方法的上下文中使用委托。

```csharp
// Fig. 21.6: Delegates.cs
// Using delegates to pass functions as arguments.
using System;
using System.Collections.Generic;

class Delegates
{
   // delegate for a function that receives an int and returns a bool
   public delegate bool NumberPredicate(int number);

   static void Main()
   {
      int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

      // create an instance of the NumberPredicate delegate type
      NumberPredicate evenPredicate = IsEven;

      // call IsEven using a delegate variable
      Console.WriteLine(
         $"Call IsEven using a delegate variable: {evenPredicate(4)}");

      // filter the even numbers using method IsEven
      List<int> evenNumbers = FilterArray(numbers, evenPredicate);

      // display the result
      DisplayList("Use IsEven to filter even numbers: ", evenNumbers);

      // filter the odd numbers using method IsOdd
      List<int> oddNumbers = FilterArray(numbers, IsOdd);

      // display the result
      DisplayList("Use IsOdd to filter odd numbers: ", oddNumbers);

      // filter numbers greater than 5 using method IsOver5
      List<int> numbersOver5 = FilterArray(numbers, IsOver5);

      // display the result
      DisplayList("Use IsOver5 to filter numbers over 5: ", numbersOver5);
   }

   // select an array's elements that satisfy the predicate
   private static List<int> FilterArray(int[] intArray,
      NumberPredicate predicate)
   {
      // hold the selected elements
      var result = new List<int>();

      // iterate over each element in the array
      foreach (var item in intArray)
      {
         // if the element satisfies the predicate
         if (predicate(item)) // invokes method referenced by predicate
         {
            result.Add(item); // add the element to the result
         }
      }
      return result; // return the result
   }

   // determine whether an int is even
   private static bool IsEven(int number) => number % 2 == 0;

   // determine whether an int is odd
   private static bool IsOdd(int number) => number % 2 == 1;

   // determine whether an int is greater than 5
   private static bool IsOver5(int number) => number > 5;

   // display the elements of a List
   private static void DisplayList(string description, List<int> list)
   {
       Console.Write(description); // display the output's description

       // iterate over each element in the List
       foreach (var item in list)
       {
           Console.Write($"{item} "); // print item followed by a space
       }
       Console.WriteLine(); // add a new line
   }
}
```

> 使用委托变量调用 IsEven: True
> 使用 IsEven 筛选偶数: 2 4 6 8 10
> 使用 IsOdd 筛选奇数: 1 3 5 7 9
> 使用 IsOver5 筛选大于 5 的数字: 6 7 8 9 10

**图 21.6 |** 使用委托将函数作为参数传递。（第 2 部分，共 2 部分。）

### 21.8.1 声明委托类型

第 9 行定义了一个名为 NumberPredicate 的委托类型。此类型的变量可以存储对任何接受一个 int 参数并返回 bool 的方法的引用。声明委托类型时，在方法头前加上关键字 delegate（置于 public 或 private 等访问说明符之后），并在方法头后加上分号。委托类型声明仅包含方法头——该方法头描述了一组具有特定参数和特定返回类型的方法。

### 21.8.2 声明委托变量

第 16 行将 evenPredicate 声明为 NumberPredicate 变量，并用表达式体 IsEven 方法（第 62 行）的引用对其进行初始化。由于 IsEven 方法的签名与 NumberPredicate 委托的签名匹配，因此可以使用 NumberPredicate 类型的变量引用 IsEven。现在，变量 evenPredicate 可以用作 IsEven 方法的别名。NumberPredicate 变量可以保存对任何接受 int 并返回 bool 的方法的引用。第 19–20 行使用变量 evenPredicate 调用 IsEven 方法，然后显示结果。委托引用的方法是通过使用委托变量的名称来代替方法名来调用的，如下所示：

```csharp
evenPredicate(4)
```

### 21.8.3 委托参数

委托的真正威力在于将方法引用作为参数传递给方法，就像我们在本示例中对 FilterArray 方法（第 42–59 行）所做的那样。该方法接受以下参数：

- 一个 int 数组，以及
- 一个引用用于筛选数组元素的方法的 NumberPredicate。

该方法返回一个 List<int>，其中仅包含满足 NumberPredicate 指定条件的 int 值。FilterArray 返回一个 List，因为我们事先不知道结果中将包含多少个元素。

foreach 语句（第 49–56 行）对数组中的每个元素调用一次 NumberPredicate 委托引用的方法（第 52 行）。如果方法调用返回 true，则将该元素包含在 result 中。NumberPredicate 保证返回 true 或 false，因为任何被 NumberPredicate 引用的方法都必须返回 bool——这由 NumberPredicate 委托类型的定义（第 9 行）规定。第 23 行将 int 数组（numbers）和引用 IsEven 方法的 NumberPredicate（evenPredicate）传递给 FilterArray。FilterArray 随后在每个数组元素上调用 NumberPredicate 委托。第 23 行将 FilterArray 返回的 List 赋值给变量 evenNumbers，第 26 行调用 DisplayList 方法（第 71–82 行）来显示结果。

### 21.8.4 将方法名直接传递给委托参数

第 29 行调用 FilterArray 方法来选择数组中的奇数。在这种情况下，我们将方法名 IsOdd（在第 65 行定义）作为 FilterArray 的第二个参数传递，而不是创建 NumberPredicate 变量。第 32 行显示仅包含奇数的结果。第 35 行调用 FilterArray 方法来选择数组中大于 5 的数字，使用方法 IsOver5（在第 68 行定义）作为 FilterArray 的第二个参数。第 38 行显示大于 5 的元素。

## 21.9 Lambda 表达式

Lambda 表达式允许你定义简单的匿名方法——即没有名称且在分配给委托或传递给委托参数的位置定义的方法。在许多情况下，使用 Lambda 表达式可以减小代码大小并降低使用委托的复杂性。正如你在后续示例中将看到的，Lambda 表达式与 LINQ 查询中的 where 子句结合使用时尤其强大。图 21.7 使用 Lambda 表达式重新实现了图 21.6 的示例，而不使用显式声明的方法 IsEven、IsOdd 和 IsOver5。

