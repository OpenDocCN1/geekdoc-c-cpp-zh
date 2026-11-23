

```
twodim[0, 1] = 2;
twodim[0, 2] = 3;
twodim[0, 1] = 4;
twodim[1, 1] = 5;
twodim[1, 2] = 6;
twodim[2, 0] = 7;
twodim[2, 1] = 8;
twodim[2, 2] = 9;
```

> **注意** 在声明数组后，无法更改数组的秩。

如果预先知道元素的值，还可以使用数组索引器来初始化二维数组。初始化数组时，使用一对外部花括号，并在外部花括号内部使用花括号来初始化每一行：

```
int[,] twodim = {
    { 1, 2, 3 },
    { 4, 5, 6 },
    { 7, 8, 9 }
};
```

> **注意** 使用数组初始化器时，必须初始化数组的每个元素。无法将某些值的初始化推迟到以后进行。

通过在括号内使用两个逗号，可以声明三维数组：

```
int[,,] threedim = {
    { { 1, 2 }, { 3, 4 } },
    { { 5, 6 }, { 7, 8 } },
    { { 9, 10 }, { 11, 12 } }
};
Console.WriteLine(threedim[0, 1, 1]);
```

## 锯齿数组

二维数组具有矩形大小（例如，3 × 3 个元素）。锯齿数组在调整数组大小时提供了更多灵活性。使用锯齿数组时，每一行可以具有不同的大小。

图 6-4 将具有 3 × 3 个元素的二维数组与锯齿数组进行了对比。所示的锯齿数组包含三行，第一行包含两个元素，第二行包含六个元素，第三行包含三个元素。

| 二维数组 |
|---|
| 1 | 2 | 3 |
| 4 | 5 | 6 |
| 7 | 8 | 9 |

| 锯齿数组 |
|---|
| 1 | 2 |
| 3 | 4 | 5 | 6 | 7 | 8 |
| 9 | 10 | 11 |

图 6-4

声明锯齿数组时，是将一对打开和关闭的括号依次放置。初始化锯齿数组时，仅设置第一对括号中定义的行数大小。定义行内元素数量的第二组括号保持为空，因为每一行的元素数量不同。接下来，可以为每一行设置元素数量：

```
int[][] jagged = new int[3][];
jagged[0] = new int[2] { 1, 2 };
jagged[1] = new int[6] { 3, 4, 5, 6, 7, 8 };
jagged[2] = new int[3] { 9, 10, 11 };
```

可以使用嵌套的 `for` 循环遍历锯齿数组的所有元素。在外部 `for` 循环中遍历每一行，内部 `for` 循环遍历行内的每个元素：

```
for (int row = 0; row < jagged.Length; row++)
{
    for (int element = 0; element < jagged[row].Length; element++)
    Console.WriteLine("row: {0}, element: {1}, value: {2}", row, element,
    jagged[row][element]);
}
```

迭代的输出显示行以及行内的每个元素：

```
row: 0, element: 0, value: 1
row: 0, element: 1, value: 2
row: 1, element: 0, value: 3
row: 1, element: 1, value: 4
row: 1, element: 2, value: 5
row: 1, element: 3, value: 6
row: 1, element: 4, value: 7
row: 1, element: 5, value: 8
row: 2, element: 0, value: 9
row: 2, element: 1, value: 10
row: 2, element: 2, value: 11
```

## 数组类

使用括号声明数组是使用 `Array` 类的 C# 表示法。在幕后，使用 C# 语法会创建一个从抽象基类 `Array` 派生的新类。这使得可以将 `Array` 类中定义的方法和属性与每个 C# 数组一起使用。例如，你已经使用了 `Length` 属性，或通过使用 `foreach` 语句遍历了数组。这样做，你正在使用 `Array` 类的 `GetEnumerator()` 方法。

`Array` 类实现的其他属性包括 `LongLength`（用于项数无法放入整数中的数组）和 `Rank`（用于获取维数）。

让我们通过深入了解各种功能，来查看 `Array` 类的其他成员。

### 创建数组

`Array` 类是抽象的，因此无法使用构造函数创建数组。但是，除了使用 `C#` 语法创建数组实例外，还可以使用静态 `CreateInstance()` 方法创建数组。如果你预先不知道元素的类型，这非常有用，因为可以将类型作为 `Type` 对象传递给 `CreateInstance()` 方法。

以下示例演示如何创建大小为 5 的 `int` 类型数组。`CreateInstance()` 方法的第一个参数要求元素类型，第二个参数定义大小。可以使用 `SetValue()` 方法设置值，并使用 `GetValue()` 方法读取值（代码文件 `SimpleArrays/Program.cs`）：

```
Array intArray1 = Array.CreateInstance(typeof(int), 5);
for (int i = 0; i < 5; i++)
{
    intArray1.SetValue(i, i);
}
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(intArray1.GetValue(i));
}
```

还可以将创建的数组强制转换为声明为 `int[]` 的数组：

```
int[] intArray2 = (int[])intArray1;
```

`CreateInstance()` 方法有许多重载，可用于创建多维数组和创建非基于 0 的数组。以下示例创建一个具有 2 × 3 个元素的二维数组。第一个维度是基于 1 的；第二个维度是基于 10 的：

```
int[] lengths = { 2, 3 };
int[] lowerBounds = { 1, 10 };
Array racers = Array.CreateInstance(typeof(Person), lengths, lowerBounds);
```

设置数组元素时，`SetValue()` 方法接受每个维度的索引：

```
racers.SetValue(new Person
{
    FirstName = "Alain",
    LastName = "Prost",
}, index1: 1, index2: 10);
racers.SetValue(new Person
{
    FirstName = "Emerson",
    LastName = "Fittipaldi",
}, 1, 11);
racers.SetValue(new Person
{
    FirstName = "Ayrton",
    LastName = "Senna",
}, 1, 12);
racers.SetValue(new Person
{
    FirstName = "Michael",
    LastName = "Schumacher",
}, 2, 10);
racers.SetValue(new Person
{
    FirstName = "Fernando",
    LastName = "Alonso",
}, 2, 11);
racers.SetValue(new Person
{
    FirstName = "Jenson",
    LastName = "Button",
}, 2, 12);
```

尽管数组不是基于 0 的，但仍可以使用常规 C# 表示法将其分配给变量。只需注意不要越界即可：

```
Person[,] racers2 = (Person[,])racers;
Person first = racers2[1, 10];
Person last = racers2[2, 12];
```

### 复制数组

由于数组是引用类型，将一个数组变量赋值给另一个变量只是得到两个引用同一数组的变量。对于复制数组，数组实现了 ICloneable 接口。该接口定义的 Clone() 方法创建数组的浅表副本。

![](img/9fdff676649c44eb6299d9627f96c2c3_197_0.png)

如果数组元素是值类型，如以下代码段所示，则会复制所有值（参见图 6-5）：

```
int[] intArray1 = { 1, 2 };
int[] intArray2 = (int[])intArray1.Clone();
```

如果数组包含引用类型，则只复制引用，而不复制元素。图 6-6 显示了变量 beatles 和 beatlesClone，其中 beatlesClone 是通过从 beatles 调用 Clone() 方法创建的。beatles 和 beatlesClone 引用的 Person 对象是相同的。如果更改 beatlesClone 中某个元素的属性，则会更改 beatles 中的同一对象（代码文件 SimpleArray/Program.cs）：

![](img/9fdff676649c44eb6299d9627f96c2c3_197_1.png)

```
Person[] beatles = {
    new Person { FirstName="John", LastName="Lennon" },
    new Person { FirstName="Paul", LastName="McCartney" }
};

Person[] beatlesClone = (Person[])beatles.Clone();
```

除了使用 Clone() 方法外，还可以使用 Array.Copy() 方法，它也会创建浅表副本。但是，Clone() 和 Copy() 之间有一个重要区别：Clone() 创建一个新数组；而使用 Copy() 时，必须传递一个具有相同秩和足够元素的现有数组。

> NOTE 如果需要对包含引用类型的数组进行深表复制，必须遍历数组并创建新对象。

### 排序

Array 类使用快速排序算法对数组中的元素进行排序。Sort() 方法要求数组中的元素实现 IComparable 接口。System.String 和 System.Int32 等简单类型实现了 IComparable，因此可以对包含这些类型的元素进行排序。

使用示例程序时，数组名称包含 string 类型的元素，可以对该数组进行排序（代码文件 SortingSample/Program.cs）：

```
string[] names = {
    "Christina Aguilera",
    "Shakira",
    "Beyonce",
    "Lady Gaga"
};
```

```
Array.Sort(names);
```

