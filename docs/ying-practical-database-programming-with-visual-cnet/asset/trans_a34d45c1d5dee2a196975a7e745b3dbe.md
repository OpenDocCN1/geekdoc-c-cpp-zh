

## 4.1.3 延迟标准查询运算符

延迟标准查询运算符和非延迟运算符均根据其用途进行组织，本讨论将按照字母顺序展开。

### AsEnumerable (转换目的)

AsEnumerable 运算符方法除了将源的编译时类型从实现 IEnumerable<T> 的类型更改为 IEnumerable<T> 本身之外，没有其他作用。这意味着，如果输入序列的类型为 IEnumerable<T>，则输出序列也将转换为具有相同类型 IEnumerable 的序列。使用此运算符的示例代码如图 4.4 所示。

此查询结构的关键点在于运算符 AsEnumerable()。由于不同的数据库系统使用不同的集合和查询运算符，因此必须将这些集合转换为 IEnumerable<T> 类型，才能使用 LINQ 技术，因为 LINQ 中的所有数据操作都使用 SQO 方法，这些方法可以对 IEnumerable<T> 序列执行复杂的数据查询。如果没有此运算符，将会遇到编译错误。

```csharp
FacultyDataAdapter.SelectCommand = accCommand;
FacultyDataAdapter.Fill(ds, "Faculty");
var facultyInfo = (from fi in ds.Tables["Faculty"].AsEnumerable()
                   select new
                   {
                       FacultyName = fi.Field<string>("Faculty_Name").Equals(ComboName.Text)
                   };
foreach (var Row in facultyInfo)
{
    //Display selected Row elements...
}
```

图 4.4 运算符 AsEnumerable 的示例代码。

### Cast (转换目的)

Cast 运算符提供了一种方法，用于将输入序列中对象的类型显式转换为具有特定类型的输出序列。编译器在进行类型转换后，将 cast-expression 视为 type-type-name。需要注意的是，Cast 运算符方法作用于 IEnumerable 接口，而非 IEnumerable<T> 接口，它可以将任何具有 IEnumerable 类型的对象转换为 IEnumerable<T> 类型。使用此运算符的示例代码如图 4.5 所示。

```csharp
System.Collections.ArrayList fruits = new System.Collections.ArrayList();
fruits.Add("apple");
fruits.Add("mango");
IEnumerable<string> query = fruits.Cast<string>().Select(fruit => fruit);
foreach (string fruit in query)
    Console.WriteLine(fruit);
// The running result of this piece of codes is:
apple
mango
```

图 4.5 运算符 Cast 的示例代码。

### Join (连接目的)

两个数据源的连接是指将一个数据源中的对象与另一个数据源中共享共同属性的对象进行关联。连接是查询那些彼此之间关系无法直接遵循的数据源时的重要操作。在面向对象编程中，这可能意味着对象之间未建模的关联，例如单向关系的反向方向。单向关系的示例是 Customer 类，它具有一个类型为 City 的属性，但 City 类没有一个是 Customer 对象集合的属性。如果你有一个 City 对象列表，并且想要查找每个城市中的所有客户，可以使用连接操作来查找它们。

LINQ 框架中提供的连接方法是 Join 和 GroupJoin。这些方法执行等值连接，即基于键的相等性匹配两个数据源的连接。在关系数据库术语中，Join 实现内连接，这是一种仅返回在另一个数据集中具有匹配项的对象的连接类型。GroupJoin 方法在关系数据库术语中没有直接等价物，但它实现了内连接和左外连接的超集。左外连接是一种返回第一个（左）数据源中每个元素的连接，即使它在另一个数据源中没有相关元素。使用此运算符的示例代码如图 4.6 所示。

问题是，我们希望根据 faculty.name 从 Course 表中查询选定教师教授的所有课程（course_id）。但问题是，Course 表中没有 faculty_name 列，只有 faculty_id 与相关的 course_id 关联。因此，我们必须首先根据 faculty_name 从 Faculty 表中获取 faculty_id，然后根据查询到的 faculty_id 从 Course 表中查询 course_id。可以通过使用图 4.6 中所示的连接运算符方法有效地解决此问题。

```csharp
var courseInfo = Courses
    Join (Faculty, c1 => d.course_id, o => o.faculty_id,
        Where ((i.faculty_name == "ComboName.Text),
        Select new
        {
            course_id = d.course_id
        }
    );
foreach (var cid in courseInfo)
{
    CourseList.Items.Add(cid.course_id);
}
```

图 4.6 运算符 Join 的示例代码。

### OfType (转换目的)

此运算符方法通过使用延迟执行来实现。即时返回值是一个对象，它存储执行操作所需的所有信息。此方法表示的查询不会在对象通过直接调用其 GetEnumerator 方法或在 Visual C# 中使用 foreach 进行枚举之前执行。使用此运算符的示例代码如图 4.7 所示。

OfType<T>(IEnumerable) 方法仅返回 source 中可以转换为类型 TResult 的元素。如果要在元素无法转换为类型 TResult 时接收异常，请改用 Cast<T>(IEnumerable)。

```csharp
System.Collections.ArrayList fruits = new System.Collections.ArrayList(2);
fruits.Add("Mango");
fruits.Add("Orange");
// Apply OfType() to the ArrayList.
IEnumerable<string> query = fruits.OfType<string>();
Console.WriteLine("Elements of type 'string' are:");
foreach (string fruit in query)
    Console.WriteLine(fruit);
// The running result of this piece of codes is:
// Elements of type 'string' are:
// Mango
// Orange
```

图 4.7 运算符 OfType 的示例代码。

此方法是少数几个可以应用于具有非参数化类型的集合（例如 ArrayList）的标准查询运算符方法之一。这是因为 OfType<TResult>() 扩展了类型 IEnumerable<T>。OfType<TResult>() 不仅可以应用于基于参数化 IEnumerable<T> 类型的集合，还可以应用于基于非参数化 IEnumerable 类型的集合。通过将 OfType<TResult>() 应用于实现 IEnumerable 的集合，你将获得使用标准查询运算符查询该集合的能力。例如，将 OfType<TResult>() 的类型参数指定为 Object，将在 C# 中返回类型为 IEnumerable<Object> 的对象，标准查询运算符可以应用于该对象。

### OrderBy (排序目的)

此运算符方法用于根据 keySelector 方法将输入序列的元素按升序排序。输出序列将是类型为 IOrderedEnumerable<T> 的有序序列。IEnumerable 和 IQueryable 类都包含此运算符方法。使用此运算符的示例代码如图 4.8 所示。

```csharp
public static void OrderByEx()
{
    Pet[] pets = { new Pet { Name="Barley", Age=8 },
                   new Pet { Name="Boots", Age=4 },
                   new Pet { Name="Whiskers", Age=1 } };
    IEnumerable<Pet> query = pets.OrderBy(pet => pet.Age);
    foreach (Pet pet in query)
        Console.WriteLine("{0} - {1}", pet.Name, pet.Age);
}
// The running result of this piece of codes is:
// Whiskers - 1
// Boots - 4
// Barley - 8
```

图 4.8 运算符 OrderBy 的示例代码。

### Select (投影目的)

IEnumerable 和 IQueryable 类都包含此运算符方法。此运算符方法通过使用延迟执行来实现。即时返回值是一个对象，它存储执行操作所需的所有信息。此方法表示的查询不会在对象通过直接调用其 GetEnumerator 方法或在 Visual C# 中使用 foreach 进行枚举之前执行。

此投影方法需要转换函数 selector，为源序列 source 中的每个值生成一个值。如果 selector 返回的值本身是一个集合，则由使用者手动遍历子序列。在这种情况下，让查询返回单个合并的值序列可能更好。要实现此目的，请使用 SelectMany 方法而不是 Select。虽然 SelectMany 的工作方式与 Select 类似，但它的区别在于转换函数返回一个集合，然后在返回之前将其展开到 SelectMany。

在查询表达式语法中，Visual C# 子句中的 select 翻译为对 Select 的调用。使用此运算符的示例代码如图 4.9 所示。

```csharp
IEnumerable<int> squares = Enumerable.Range(1, 5).Select(x => x * x);
foreach (int num in squares)
    Console.WriteLine(num);
// the running result of this piece of codes is:
1
4
9
16
25
```

图 4.9 运算符 Select 的示例代码。

### Where (限制目的)

IEnumerable 和 IQueryable 类都包含此运算符方法。此方法通过使用延迟执行来实现。即时返回值是一个对象，它存储执行操作所需的所有信息。此方法表示的查询不会在对象通过直接调用其 GetEnumerator 方法或在 Visual C# 中使用 foreach 进行枚举之前执行。使用此运算符的示例代码如图 4.10 所示。

```csharp
List<string> fruits = new List<string> { "apple", "banana", "mango", "orange",
    "blueberry", "grape", "strawberry" };
IEnumerable<string> query = fruits.Where(fruit => fruit.Length < 6);
foreach (string fruit in query)
    Console.WriteLine(fruit);
// the running result of this piece of codes is:
apple
mango
grape
```

图 4.10 运算符 Where 的示例代码。

