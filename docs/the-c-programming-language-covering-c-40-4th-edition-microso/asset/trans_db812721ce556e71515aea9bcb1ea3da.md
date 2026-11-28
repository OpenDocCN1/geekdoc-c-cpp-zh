

```
rank-specifier:
[ dim-separators_opt ]

dim-separators:
,
dim-separators ,
```

非数组类型是指任何本身不是数组类型的类型。

数组类型的秩由数组类型中最左侧的秩说明符给出。秩说明符表示该数组的秩为秩说明符中“，”标记的数量加一。

- 形式为 T[R] 的数组类型是秩为 R 且元素类型为非数组类型 T 的数组。
- 形式为 T[R][R]...[Rn] 的数组类型是秩为 R 且元素类型为 T[R]...[Rn] 的数组。

实际上，在最终的非数组元素类型之前，秩说明符是从左到右读取的。类型 int[,,][,] 是 int 的二维数组的三维数组的一维数组。

> **ERIC LIPPERT** 数组的数组的秩说明符是“逆序”读取的，这一事实经常让人感到困惑。实际上，此方案的好处在于索引操作的顺序与声明顺序相同；你会按 arr[a][b,c,d][e,f] 这样索引复杂的数组。

在运行时，数组类型的值可以是 null，也可以是该数组类型实例的引用。

### 12.1.1 System.Array 类型

System.Array 类型是所有数组类型的抽象基类型。从任何数组类型到 System.Array 存在隐式引用转换（§6.1.6），从 System.Array 到任何数组类型存在显式引用转换（§6.2.4）。请注意，System.Array 本身并不是数组类型。相反，它是所有数组类型派生自的类类型。

在运行时，类型为 System.Array 的值可以是 null，也可以是任何数组类型实例的引用。

### 12.1.2 数组与泛型 IList 接口

一维数组 T[] 实现接口 System.Collections.Generic.IList<T>（简称 IList<T>）及其基接口。因此，从 T[] 到 IList<T> 及其基接口存在隐式转换。此外，如果从 S 到 T 存在隐式引用转换，则 S[] 实现 IList<T>，并且从 S[] 到 IList<T> 及其基接口存在隐式引用转换（§6.1.6）。如果从 S 到 T 存在显式引用转换，则从 S[] 到 IList<T> 及其基接口存在显式引用转换（§6.2.4）。例如：

```csharp
using System.Collections.Generic;

class Test
{
    static void Main()
    {
        string[] sa = new string[5];
        object[] oa1 = new object[5];
        object[] oa2 = sa;
        IList<string> lst1 = sa; // Okay
        IList<string> lst2 = oa1; // Error: cast needed
        IList<object> lst3 = sa; // Okay
        IList<object> lst4 = oa1; // Okay
        IList<string> lst5 = (IList<string>)oa1; // Exception
        IList<string> lst6 = (IList<string>)oa2; // Okay
    }
}
```

赋值 lst2 = oa1 会产生编译时错误，因为从 object[] 到 IList<string> 的转换是显式转换，而非隐式转换。强制转换 (IList<string>)oa1 会在运行时抛出异常，因为 oa1 引用的是 object[] 而非 string[]。然而，强制转换 (IList<string>)oa2 不会抛出异常，因为 oa2 引用的是 string[]。

只要从 S[] 到 IList<T> 存在隐式或显式引用转换，就从 IList<T> 及其基接口到 S[] 存在显式引用转换（§6.2.4）。

当数组类型 S[] 实现 IList<T> 时，所实现接口的某些成员可能会抛出异常。接口实现的精确行为超出了本规范的范围。

> ERIC LIPPERT 设想 CLR 在 1.0 版本中就拥有泛型类型的反事实世界很有趣。在那个反事实世界中，可能会存在泛型数组类型 Array<T>、Array2<T> 等等。在这个世界中，复杂数组类型的声明变得更加清晰：Array<Array2<int>> 是一个一维数组，其中每个元素都是整数的二维数组。

> BILL WAGNER 数组 T[] 通过为某些方法抛出异常来实现 IList<T>，这是那些没有良好解决方案的令人困扰的现实问题之一。IList<T> 具有添加或删除元素的方法。然而，数组的大小是固定的，无法支持其中一些方法。尽管如此，你仍然希望使用 IList<T> 接口中存在的元素随机访问功能。

## 12.2 数组创建

数组实例通过数组创建表达式（§7.6.10.4）或包含数组初始化器（§12.6）的字段或局部变量声明来创建。

创建数组实例时，会确定其秩和每个维度的长度，并在实例的整个生命周期内保持不变。换句话说，无法更改现有数组实例的秩，也无法调整其维度大小。

数组实例始终是数组类型。System.Array 类型是抽象类型，无法实例化。

通过数组创建表达式创建的数组的元素始终初始化为其默认值（§5.2）。

## 12.3 数组元素访问

数组元素通过形式为 A[I1, I2, ..., Ik] 的元素访问表达式（§7.6.6.1）来访问，其中 A 是数组类型的表达式，每个 Ix 都是 int、uint、long 或 ulong 类型的表达式，或可以隐式转换为这些类型之一或多个。数组元素访问的结果是一个变量，即由索引选定的数组元素。

数组的元素可以使用 foreach 语句（§8.8.4）进行枚举。

## 12.4 数组成员

每种数组类型都继承由 System.Array 类型声明的成员。

## 12.5 数组协变

对于任意两个引用类型 A 和 B，如果从 A 到 B 存在隐式引用转换（§6.1.6）或显式引用转换（§6.2.4），则从数组类型 A[R] 到数组类型 B[R] 也存在相同的引用转换，其中 R 是任意给定的秩说明符（但两个数组类型相同）。这种关系称为数组协变。具体来说，数组协变意味着数组类型 A[R] 的值实际上可能是数组类型 B[R] 实例的引用，前提是从 B 到 A 存在隐式引用转换。

由于数组协变，对引用类型数组元素的赋值包含运行时检查，以确保赋给数组元素的值实际上是允许的类型（§7.17.1）。例如：

```csharp
class Test
{
    static void Fill(object[] array, int index, int count, object value) {
        for (int i = index; i < index + count; i++)
            array[i] = value;
    }

    static void Main() {
        string[] strings = new string[100];
        Fill(strings, 0, 100, "Undefined");
        Fill(strings, 0, 10, null);
        Fill(strings, 90, 10, 0);
    }
}
```

Fill 方法中对 array[i] 的赋值隐式包含运行时检查，以确保 value 引用的对象要么是 null，要么是与 array 的实际元素类型兼容的实例。在 Main 中，前两次 Fill 调用成功，但第三次调用在执行对 array[1] 的第一次赋值时会抛出 System.ArrayTypeMismatchException。异常的原因是装箱的 int 无法存储在 string 数组中。

> ERIC LIPPERT 这是我对 C#“最糟糕特性”的候选。它允许赋值在运行时失败，而源代码中没有任何迹象表明这种失败是可能的。它对极其常见的代码施加了性能开销，以使罕见场景运行得更快；安全地访问未密封引用类型的数组的频率远高于协变数组转换。我更喜欢已添加到 IEnumerable<T> 的类型安全协变。

