

已经使用了 Length 属性，或者通过使用 foreach 语句遍历了数组。这样做，你就是在使用 Array 类的 GetEnumerator 方法。

Array 类实现的其他属性包括 LongLength，用于项数无法放入整数中的数组，以及 Rank，用于获取维度数。

让我们通过深入了解各种功能，来查看 Array 类的其他成员。

## 创建数组

Array 类是抽象的，因此你不能使用构造函数来创建数组。但是，除了使用 C# 语法创建数组实例外，还可以使用静态 CreateInstance 方法来创建数组。如果你事先不知道元素的类型，这非常有用，因为类型可以作为 Type 对象传递给 CreateInstance 方法。

以下示例展示了如何创建大小为 5 的 int 类型数组。CreateInstance 方法的第一个参数要求元素的类型，第二个参数定义大小。你可以使用 SetValue 方法设置值，并使用 GetValue 方法读取值（代码文件 SimpleArrays/Program.cs）：

```
Array intArray1 = Array.CreateInstance(typeof(int), 5);
for (int i = 0; i < 5; i++)
{
    intArray1.SetValue(33, i);
}
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(intArray1.GetValue(i));
}
```

你也可以将创建的数组强制转换为声明为 int[] 的数组：

```
int[] intArray2 = (int[]) intArray1;
```

CreateInstance 方法有许多重载，用于创建多维数组和创建非 0 基的数组。以下示例创建一个带有 2 x 3 个元素的二维数组。第一个维度是 1 基；第二个维度是 10 基：

```
int[] lengths = { 2, 3 };
int[] lowerBounds = { 1, 10 };
Array racers = Array.CreateInstance(typeof(Person), lengths, lowerBounds);
```

设置数组元素时，SetValue 方法接受每个维度的索引：

```
racers.SetValue(new Person("Alain", "Prost", 1, 10));
racers.SetValue(new Person("Emerson", "Fittipaldi", 1, 11));
racers.SetValue(new Person("Myrtle", "Senna", 1, 12));
racers.SetValue(new Person("Michael", "Schumacher", 2, 10));
racers.SetValue(new Person("Fernando", "Alonso", 2, 11));
racers.SetValue(new Person("Jenson", "Button", 2, 12));
```

虽然数组不是 0 基，但你可以使用常规 C# 表示法将其赋值给变量。你只需注意不要越界：

```
Person[] racers2 = (Person[]) racers;
Person first = racers2[1, 10];
Person last = racers[2, 12];
```

## 复制数组

因为数组是引用类型，将一个数组变量赋值给另一个变量，只是得到了两个引用同一数组的变量。对于复制数组，数组实现了 ICloneable 接口。该接口定义的 Clone 方法创建数组的浅拷贝。

如果数组的元素是值类型，如以下代码段所示，则会复制所有值（参见图 7-5）：

```
int[] intArray1 = { 1, 2};
int[] intArray2 = (int[])intArray1.Clone();
```

如果数组包含引用类型，则只复制引用，而不复制元素。图 7-6 显示了变量 beatles 和 beatlesClone，其中 beatlesClone 是通过调用 beatles 的 Clone 方法创建的。beatles 和 beatlesClone 引用的 Person 对象是相同的。如果你更改 beatlesClone 中某个元素的属性，则会更改 beatles 中的同一个对象（代码文件 SimpleArray/Program.cs）：

```
Person[] beatles = {
new Person { FirstName="John", LastName="Lennon" },
new Person { FirstName="Paul", LastName="McCartney" }
};
Person[] beatlesClone = (Person[])beatles.Clone();
```

![](img/f39ef1cbdb002552be11a83e02969baf_270_0.png)

![](img/f39ef1cbdb002552be11a83e02969baf_270_1.png)

除了使用 Clone 方法，你还可以使用 Array.Copy 方法，它也会创建浅拷贝。但是，Clone 和 Copy 之间有一个重要区别：Clone 创建一个新数组；而使用 Copy 时，你必须传递一个具有相同秩和足够元素的现有数组。

> NOTE 如果你需要对包含引用类型的数组进行深拷贝，则必须遍历数组并创建新对象。

## 排序

Array 类使用快速排序算法对数组中的元素进行排序。Sort 方法要求数组中的元素实现 IComparable 接口。System.String 和 System.Int32 等简单类型实现了 IComparable，因此你可以对包含这些类型的元素进行排序。

在示例程序中，数组包含 string 类型的元素，该数组可以被排序（代码文件 SortingSample/Program.cs）：

```
string[] names = {
"Christina Aguilera",
"Shakira",
"Beyoncé",
"Lady Gaga"
};
Array.Sort(names);
foreach (var name in names)
{
    Console.WriteLine(name);
}
```

应用程序的输出显示了数组的排序结果：

Beyoncé
Christina Aguilera
Lady Gaga
Shakira

如果你在数组中使用自定义类，则必须实现 IComparable 接口。该接口仅定义一个方法 CompareTo，如果要比较的对象相等，则必须返回 0；如果实例应位于参数对象之前，则返回小于 0 的值；如果实例应位于参数对象之后，则返回大于 0 的值。

将 Person 类更改为实现 IComparable<Person> 接口。比较首先使用 String 类的 Compare 方法对 LastName 的值进行比较。如果 LastName 具有相同的值，则比较 FirstName（代码文件 SortingSample/Person.cs）：

```
public class Person : IComparable<Person>
{
    public int CompareTo(Person other)
    {
        if (other == null) return 1;
        int result = String.Compare(this.LastName, other.LastName);
        if (result == 0)
        {
            result = String.Compare(this.FirstName, other.FirstName);
        }
        return result;
    }
}
```

现在可以按姓氏对 Person 对象数组进行排序了（代码文件 SortingSample/Program.cs）：

```
Person[] persons = {
    new Person("Damon", "Hill"),
    new Person("Niki", "Lauda"),
    new Person("Ayrton", "Senna"),
    new Person("Graham", "Hill")
};
Array.Sort(persons);
foreach (var p in persons)
{
    Console.WriteLine(p);
}
```

使用 Person 类的排序，输出返回按姓氏排序的名称：

Damon Hill
Graham Hill
Niki Lauda
Ayrton Senna

如果 Person 对象应以不同方式排序，或者你没有更改用作数组元素的类的选项，则可以实现 IComparer 或 IComparer<T> 接口。这些接口定义 Compare 方法。应该比较的类必须实现其中一个接口。IComparer 接口与要比较的类无关。这就是为什么 Compare 方法定义了两个应进行比较的参数。返回值与 IComparable 接口的 CompareTo 方法类似。

PersonComparer 类实现了 IComparer<Person> 接口，用于按 firstName 或 lastName 对 Person 对象进行排序。枚举 PersonComparerType 定义了 PersonComparer 可用的不同排序选项：FirstName 和 LastName。比较的方式由 PersonComparer 类的构造函数定义，其中设置了 PersonComparerType 值。Compare 方法使用 switch 语句实现，以按 LastName 或 FirstName 进行比较（代码文件 SortingSample/PersonComparer.cs）：

```
public enum PersonComparerType
{
    FirstName,
    LastName
}

public class PersonComparer : IComparer<Person>
{
    private PersonComparerType _compareType;
    public PersonComparer(PersonComparerType compareType) =>
        _compareType = compareType;

    public int Compare(Person x, Person y)
    {
        if (x is null && y is null) return 0;
        if (x is null) return 1;
        if (y is null) return -1;

        switch (_compareType)
        {
            case PersonComparerType.FirstName:
                return string.Compare(x.FirstName, y.FirstName);
            case PersonComparerType.LastName:
                return string.Compare(x.LastName, y.LastName);
            default:
                throw new ArgumentException("unexpected compare type");
        }
    }
}
```

现在你可以将 PersonComparer 对象传递给 Array.Sort 方法的第二个参数。在这里，人们按 first name 排序（代码文件 SortingSample/Program.cs）：

```
Array.Sort(people, new PersonComparer(PersonComparerType.FirstName));
foreach (var p in people)
{
    Console.WriteLine(p);
}
```

persons 数组现在已按 first name 排序：

- Ayrton Senna
- Damon Hill
- Graham Hill
- Niki Lauda

> NOTE Array 类还提供需要委托作为参数的 Sort 方法。使用此参数，你可以传递一个方法来比较两个对象，而不是依赖 IComparer 或 IComparer<T> 接口。第 8 章“委托、Lambda 表达式和事件”讨论了如何使用委托。

