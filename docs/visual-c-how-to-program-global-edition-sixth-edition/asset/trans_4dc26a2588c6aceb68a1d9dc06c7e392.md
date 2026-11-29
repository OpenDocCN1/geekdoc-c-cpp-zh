

| 类 | 实现的接口 | 描述 |
| :--- | :--- | :--- |
| BitArray | ICollection | 一种内存高效的位数组，其中每个位的 0 或 1 值表示布尔值 false 或 true。练习 21.14 要求你使用 BitArray 实现用于查找素数的埃拉托斯特尼筛法算法。 |
| Hashtable | IDictionary | 一种无序的键-值对集合，可通过键快速访问。 |
| Queue | ICollection | 一种先进先出 (FIFO) 集合。有关队列的信息，请参见第 19.6 节。 |
| SortedList | IDictionary | 一种按键排序并可通过键或索引访问的键-值对集合。 |
| Stack | ICollection | 一种后进先出 (LIFO) 集合。有关栈的信息，请参见第 19.5 节。 |

图 21.2 | 一些 .NET Framework 集合类。（第 2 部分，共 2 部分。）

我们还将讨论 IEnumerable<T> 接口。每个集合类的枚举器都允许我们遍历集合。虽然这些枚举器的实现不同，但它们都实现了 IEnumerable<T> 接口，以便应用可以遍历集合的元素（例如，使用 foreach 语句）。在下一节中，我们将通过考察枚举器和数组操作功能来开始讨论。集合类直接或间接实现 ICollection<T> 和 IEnumerable<T>（或其面向对象的等效项 ICollection 和 IEnumerable，用于旧版集合）。

## 21.3 类 Array 和枚举器

第 8 章介绍了基本的数组处理功能。所有数组都隐式继承自抽象基类 Array（命名空间 System）；该类定义了属性 Length，用于指定数组中的元素数量。此外，类 Array 提供用于处理数组算法的静态方法。通常，类 Array 会重载这些方法——例如，Array 方法 Reverse 可以反转整个数组或指定元素范围中元素的顺序。要获取类 Array 静态方法的完整列表，请访问

https://msdn.microsoft.com/library/system.array

图 21.3 演示了类 Array 的几个静态方法。

```csharp
// Fig. 21.3: UsingArray.cs
// Array class static methods for common array manipulations.

using System;
using static System.Array;

using System.Collections;

// demonstrate algorithms of class Array
class UsingArray
{
   private static int[] intValues = { 1, 2, 3, 4, 5, 6 };
   private static double[] doubleValues = { 8.4, 9.3, 0.2, 7.9, 3.4 };
   private static int[] intValuesCopy;

   // method Main demonstrates class Array's methods
   static void Main()
   {
      intValuesCopy = new int[intValues.Length]; // defaults to zeroes

      Console.WriteLine("Initial array values:\n");
      PrintArrays(); // output initial array contents

      // sort double values
      Sort(doubleValues); // unqualified call to Array static method Sort

      // copy intValues into intValuesCopy
      Array.Copy(intValues, intValuesCopy, intValues.Length);

      Console.WriteLine("\nArray values after Sort and Copy:\n");
      PrintArrays(); // output array contents
      Console.WriteLine();

      // search for 5 in intValues
      int result = Array.BinarySearch(intValues, 5);
      Console.WriteLine(result > 0 ?
         $"5 found at element {result} in intValues" :
         "5 not found in intValues");

      // search for 8763 in intValues
      result = Array.BinarySearch(intValues, 8763);
      Console.WriteLine(result > 0 ?
         $"8763 found at element {result} in intValues" :
         "8763 not found in intValues");
   }

   // output array content with enumerators
   private static void PrintArrays()
   {
      Console.Write("doubleValues: ");

      // iterate through the double array with an enumerator
      IEnumerator enumerator = doubleValues.GetEnumerator();
      while (enumerator.MoveNext())
      {
         Console.Write($"{enumerator.Current} ");
      }

      Console.WriteLine("\nintValues: ");

      // iterate through the int array with an enumerator
      enumerator = intValues.GetEnumerator();

      while (enumerator.MoveNext())
      {
         Console.WriteLine("{0} ", enumerator.Current);
      }

      Console.WriteLine("\nintValuesCopy: ");

      // iterate through the second int array with a foreach statement
      foreach (var element in intValuesCopy)
      {
         Console.WriteLine("{0} ", element);
      }

      Console.WriteLine();
   }
}
```

初始数组值：
doubleValues: 8.4 9.3 0.2 7.9 3.4
intValues: 1 2 3 4 5 6
intValuesCopy: 0 0 0 0 0 0
排序和复制后的数组值：
doubleValues: 0.2 3.4 7.9 8.4 9.3
intValues: 1 2 3 4 5 6
intValuesCopy: 1 2 3 4 5 6
在 intValues 的元素 4 处找到 5
在 intValues 中未找到 8763

图 21.3 | 类 Array 用于常见数组操作的静态方法。（第 3 部分，共 3 部分。）

## 21.3.1 C# 6 using static 指令

第 3 行和第 5 行的 using 指令包含命名空间 System（用于类 Array 和 Console）和 System.Collections（用于接口 IEnumerator，我们稍后将讨论）。第 4 行引入了 C# 6 的 using static 指令，用于在不完全限定名称的情况下访问类型的静态成员——在此例中，即类 Array 的静态成员。第 23 行

```
Sort(doubleValues); // unqualified call to Array static method Sort
```

显示了对 Array 静态方法 Sort 的非限定调用，这等效于

```
Array.Sort(doubleValues); // call to Array static method Sort
```

尽管在本示例中，我们可以对类 Array 的所有静态成员使用非限定调用（例如，第 26 行的 Copy 和第 33 行及第 39 行的 BinarySearch），但使用完全限定的方法调用会使代码更易读，这能绝对明确给定静态方法属于哪个类。

## 21.3.2 类 UsingArray 的静态字段

我们的测试类声明了三个静态数组变量（第 10–12 行）。前两行分别将 intValues 和 doubleValues 初始化为 int 和 double 数组，静态变量 intValuesCopy 用于演示 Array 的 Copy 方法——它最初为 null，因此尚未引用任何数组。第 17 行将 intValuesCopy 初始化为与数组 intValues 长度相同的 int 数组。第 20 行调用 PrintArrays 方法（第 46–77 行）以输出所有三个数组的初始内容。我们稍后将讨论 PrintArrays 方法。图 21.3 的输出显示，数组 intValuesCopy 的每个元素都初始化为默认值 0。

## 21.3.3 Array 方法 Sort

第 23 行使用静态 Array 方法 Sort 将 doubleValues 按升序排序。数组中的元素必须实现 IComparable 接口（所有简单类型都如此），这使得方法 Sort 能够比较元素以确定其顺序。

## 21.3.4 Array 方法 Copy

第 26 行使用静态 Array 方法 Copy 将元素从数组 intValues 复制到数组 intValuesCopy。第一个参数是要复制的数组（intValues），第二个参数是目标数组（intValuesCopy），第三个参数是一个表示要复制的元素数量的 int（在此例中，intValues.Length 指定所有元素）。类 Array 还提供用于复制数组部分的重载。

## 21.3.5 Array 方法 BinarySearch

第 33 行和第 39 行调用静态 Array 方法 BinarySearch 对数组 intValues 执行二分查找。方法 BinarySearch 接收要在其中搜索的已排序数组以及要搜索的键。该方法返回找到键的数组索引（如果未找到键，则返回负数）。BinarySearch 假设接收的是已排序数组。其对未排序数组的行为是未定义的。第 18 章详细讨论了二分查找。

## 21.3.6 Array 方法 GetEnumerator 和接口 IEnumerator

方法 PrintArrays（第 46–77 行）使用类 Array 的方法来遍历数组的元素。类 Array 实现 IEnumerable 接口（IEnumerable<T> 的非泛型版本）。所有数组都隐式继承自 Array，因此 int[] 和 double[] 数组类型都实现了 IEnumerable 接口方法 GetEnumerator，该方法返回可遍历集合的枚举器——该方法始终返回位于第一个元素之前的枚举器。接口 IEnumerator（所有枚举器都实现该接口）定义了方法 MoveNext 和 Reset 以及属性 Current：

- MoveNext 将枚举器移动到集合中的下一个元素：第一次调用 MoveNext 会将枚举器定位到集合的第一个元素——如果存在元素，MoveNext 返回 true；否则，该方法返回 false。

- 方法 Reset 将枚举器定位到集合的第一个元素之前。

