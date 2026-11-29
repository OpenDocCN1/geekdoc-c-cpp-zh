

筛选数组关注的是获取结果的过程——遍历元素并检查它们是否满足所需条件。LINQ 指定所选元素必须满足的条件。这被称为声明式编程——与我们迄今一直在进行的命令式编程（你在其中指定执行任务的实际操作）相对。第 22–24 行中的查询指定结果应包含 values 数组中所有大于 4 的 int。它不指定如何获得这些结果——C# 编译器生成所有必要的代码，这是 LINQ 的巨大优势之一。使用 LINQ to Objects 需要 System.Linq 命名空间（第 4 行）。

```csharp
// Fig. 9.2: LINQWithSimpleArray.cs
// LINQ to Objects using an int array.
using System;
using System.Linq;

class LINQWithSimpleArray
{
   static void Main()
   {
      // create an integer array
      var values = new[] { 2, 9, 5, 0, 3, 7, 1, 4, 8, 3 };

      // display original values
      Console.Write("Original array:");
      foreach (var element in values)
      {
         Console.Write($" {element}");
      }

      // LINQ query that obtains values greater than 4 from the array
      var filtered =
         from value in values // data source is values
         where value > 4
         select value;

      // display filtered results
      Console.Write("\nArray values greater than 4:");
      foreach (var element in filtered)
      {
         Console.Write($" {element}");
      }

      // use orderby clause to sort original values in ascending order
      var sorted =
         from value in values // data source is values
         orderby value
         select value;

      // display sorted results
      Console.Write("\nOriginal array, sorted:");
      foreach (var element in sorted)
      {
         Console.Write("{0} ", element);
      }

      // sort the filtered results into descending order
      var sortFilteredResults =
         from value in filtered // data source is LINQ query filtered
         orderby value descending
         select value;

      // display the sorted results
      Console.Write(
         "\nValues greater than 4, descending order (two queries):");
      foreach (var element in sortFilteredResults)
      {
         Console.Write("{0} ", element);
      }

      // filter original array and sort results in descending order
      var sortAndFilter =
         from value in values // data source is values
         where value > 4
         orderby value descending
         select value;

      // display the filtered and sorted results
      Console.Write(
         "\nValues greater than 4, descending order (one query):");
      foreach (var element in sortAndFilter)
      {
         Console.Write("{0} ", element);
      }
      Console.WriteLine();
   }
}
```

```
Original array: 2 9 5 0 3 7 1 4 8 5
Array values greater than 4: 9 5 7 8 5
Original array, sorted: 0 1 2 3 4 5 5 7 8 9
Values greater than 4, descending order (two queries): 9 8 7 5 5
Values greater than 4, descending order (one query): 9 8 7 5 5
```

## 图 9.2 | 使用 int 数组的 LINQ to Objects（第 2 部分，共 2 部分）

## 9.2.1 from 子句

LINQ 查询以 from 子句（第 22 行）开始，该子句指定范围变量（value）和要查询的数据源（values）。范围变量表示数据源中的每个项目（一次一个），很像 foreach 语句中的控制变量。由于 value 从数组 values（一个 int 数组）中一次分配一个元素，编译器推断 value 应为 int 类型。你也可以在 from 关键字和范围变量名称之间显式声明范围变量的类型。

在 from 子句中引入范围变量，可让 IDE 在你键入查询其余部分时提供 IntelliSense。当你在代码编辑器中输入范围变量名称后跟一个点（. ）时，IDE 会显示范围变量的方法和属性，从而更轻松地构建查询。

### *隐式类型局部变量*

通常，隐式类型局部变量（使用 var 声明）用于 LINQ 查询返回的数据集合，如我们在第 21、34、47 和 61 行所做的那样。我们还使用此功能在 foreach 语句中声明控制变量。

## 9.2.2 where 子句

如果 where 子句（第 23 行）中的条件求值为 true，则选中该元素——即，它包含在结果中。在这里，数组中的 int 仅在大于 4 时才包含在结果中。对值进行测试并返回 true 或 false 的表达式称为谓词。

## 9.2.3 select 子句

对于数据源中的每个项目，select 子句（第 24 行）确定结果中出现的值。在此示例中，它是范围变量当前表示的 int，但你很快就会看到，select 子句可能包含一个表达式，该表达式在将值包含在结果之前对其进行转换。大多数 LINQ 查询以 select 子句结束。

## 9.2.4 遍历 LINQ 查询的结果

第 28–31 行使用 foreach 语句显示查询结果。如你所知，foreach 语句可以遍历数组的内容，从而让你处理数组中的每个元素。实际上，foreach 语句可以遍历数组、集合和 LINQ 查询结果的内容。第 28–31 行中的 foreach 语句遍历查询结果，显示其中的每个 int 项目。

### *LINQ 与迭代语句*

使用在显示前测试每个值的迭代语句来显示大于 4 的整数很简单。然而，这会将选择元素的代码和显示它们的代码纠缠在一起。使用 LINQ，这些被分开：

- LINQ 查询指定如何定位值，以及
- 循环访问结果

从而使代码更易于理解和维护。

## 9.2.5 orderby 子句

orderby 子句（第 36 行）按升序对查询结果进行排序。第 49 行和第 64 行在 orderby 子句中使用 descending 修饰符按降序对结果进行排序。升序修饰符也存在，但通常不使用，因为它是默认值。任何可以与同一类型的其他值进行比较的值都可以与 orderby 子句一起使用。简单类型（例如 int）的值始终可以与同一类型的另一个值进行比较；我们将在第 12 章讨论如何比较引用类型的值。

第 48–50 行和第 62–65 行中的查询生成相同的结果，但方式不同。第 48–50 行使用 LINQ 对第 22–24 行查询筛选的结果进行排序。第二个查询同时使用 where 和 orderby 子句。由于查询可以对其他查询的结果进行操作，因此可以一步一步构建查询，在方法之间传递查询结果以进行进一步处理。

## 9.2.6 接口 IEnumerable<T>

如前所述，foreach 语句可以遍历数组、集合和 LINQ 查询结果的内容。实际上，foreach 遍历任何所谓的 IEnumerable<T> 对象，这正好是大多数 LINQ 查询返回的内容。

IEnumerable<T> 是一个接口。接口定义并标准化了人与系统相互交互的方式。例如，收音机上的控件充当收音机用户与收音机内部组件之间的接口。控件允许用户执行有限的一组操作（例如，更换电台、调节音量以及在 AM 和 FM 之间选择），不同的收音机可能以不同方式实现控件（例如，使用推按钮、旋钮或语音命令）。接口指定收音机允许用户执行哪些操作，但不指定如何实现这些操作。同样，驾驶员与手动变速器汽车之间的接口包括方向盘、变速杆、离合器、油门踏板和刹车踏板。几乎所有手动变速器汽车都有相同的接口，使得会开一辆手动变速器汽车的人也能开另一辆。

软件对象也通过接口进行通信。C# 接口描述了一组可以在对象上调用的方法和属性——例如，告诉对象执行某项任务或返回某些信息。IEnumerable<T> 接口描述了任何可迭代对象的功能，因此提供用于访问每个元素的方法和属性。实现接口的类必须声明该接口描述的所有方法和属性。

大多数 LINQ 查询返回一个 IEnumerable<T> 对象——有些查询返回单个值（例如，int 数组元素的总和）。对于返回 IEnumerable<T> 对象的查询，你可以使用 foreach 语句遍历查询结果。表示法 <T> 指示该接口是泛型接口，可用于任何类型的数据（例如，int、string 或 Employee）。你将在 9.4 节了解有关 <T> 表示法的更多信息。在 12.7 节中，我们将讨论接口并展示如何定义自己的接口。在第 20 章中，我们将详细介绍泛型。

## 9.3 使用 LINQ 查询 Employee 对象数组

LINQ 不限于查询 int 等简单类型的数组。它可以用于任何数据类型的数组，包括 string 和用户定义的类。当查询没有定义明确的含义时，无法使用 LINQ——例如，你不能在不可比较的值上使用 orderby。.NET 中的可比较类型是实现 IComparable 接口的类型，该接口将在 20.4 节中讨论。所有内置类型，如 string、int 和 double 都实现 IComparable。图 9.3 介绍了 Employee 类。图 9.4 使用 LINQ 查询 Employee 对象数组。

