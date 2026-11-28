

```csharp
private readonly Student[] students = new[]
{
    new Student { Id = 1, FirstName = "John", LastName = "Doe" },
    new Student { Id = 2, FirstName = "Jane", LastName = "Roe" },
    new Student { Id = 3, FirstName = "Max", LastName = "Lane" }
};
```

```csharp
private readonly Registration[] registrations = new[]
{
    new Registration { StudentId = 1, CourseId = 101, DateRegistered = new DateTime(2018, 2, 15) },
    new Registration { StudentId = 1, CourseId = 102, DateRegistered = new DateTime(2018, 2, 15) },
    new Registration { StudentId = 2, CourseId = 102, DateRegistered = new DateTime(2018, 2, 17) }
};
```

使用查询语法时，LINQ 查询会与相应的 SQL 查询非常相似：

```csharp
var query = from student in students
            join registration in registrations
            on student.Id equals registration.StudentId
            select new { student.Id, student.FirstName, student.LastName, registration.CourseId, registration.DateRegistered };
```

对于内联接，使用 join 子句。它由两部分组成：

-   on 关键字之前的第一部分使用与 from 子句相同的语法指定第二个数据源。
-   on 关键字之后的第二部分指定匹配两个数据源中项目的条件。

使用方法语法时，内联接查询与 SQL 查询只有少数相似之处：

```csharp
var query = students.Join(registrations,
    student => student.Id,
    registration => registration.StudentId,
    (student, registration) => new { student.Id, student.FirstName, student.LastName, registration.CourseId, registration.DateRegistered });
```

Join 方法的参数包括第二个数据源，以及用于在两个数据源中选择匹配值的委托。这里不需要单独调用 Select 方法。相反，投影委托作为最后一个参数传递给 Join 方法。

可以在单个查询中组合多个内联接。为此，让我们添加第三个数据源：

```csharp
private readonly StudentGrade[] grades = new[] {
    new StudentGrade { StudentId = 1, CourseId = 102, GradingDate = new DateTime(2018, 6, 10), Grade = 9 },
    new StudentGrade { StudentId = 2, CourseId = 102, GradingDate = new DateTime(2018, 6, 10), Grade = 10 }
};
```

在查询语法中，第二个联接直接跟在第一个联接之后：

```csharp
var query = from student in students
            join registration in registrations
            on student.Id equals registration.StudentId
            join grade in grades
            on new { registration.StudentId, registration.CourseId } equals new { grade.StudentId, grade.CourseId }
            select new { student.Id, student.FirstName, student.LastName, registration.CourseId, registration.DateRegistered, grade.Grade };
```

在第二个内联接中，使用两个属性来匹配项目。在这种情况下，必须创建匿名类型。

方法语法也必须使用相同的方法：

```csharp
var query = students.Join(registrations,
    student => student.Id,
    registration => registration.StudentId,
    (student, registration) => new { student.Id, student.FirstName, student.LastName, registration.StudentId, registration.CourseId, registration.DateRegistered })
    .Join(grades,
        joined => new { joined.StudentId, joined.CourseId },
        grade => new { grade.StudentId, grade.CourseId },
        (joined, grade) => new { joined.Id, joined.FirstName, joined.LastName, joined.CourseId, joined.DateRegistered, grade.Grade });
```

注意：使用方法语法执行多个联接时有一个重要细节。由于投影是 Join 方法的一部分，第二个 Join 方法所需的任何属性'必须'包含在第一个 Join 调用的投影结果中。在上面的示例中，正是出于这个原因，我必须包含 StudentId 属性。

左外联接与内联接类似，但有一个区别。除了内联接的结果之外，它还包含第一个数据源中在第二个数据源中没有匹配项的项目。它们仅出现一次，第二个数据源中缺失的数据使用 null 值。

| Id | 名 | 姓 |
|---|---|---|
| 1 | John | Doe |
| 2 | Jane | Roe |
| 3 | Max | Lane |

| 学生 Id | 课程 Id | 注册日期 |
|---|---|---|
| 1 | 101 | 2018-02-15 |
| 1 | 102 | 2018-02-15 |
| 2 | 102 | 2018-02-17 |

| Id | 名 | 姓 | 课程 Id | 注册日期 |
|---|---|---|---|---|
| 1 | John | Doe | 101 | 2018-02-15 |
| 1 | John | Doe | 102 | 2018-02-15 |
| 2 | Jane | Roe | 102 | 2018-02-17 |
| 3 | Max | Lane | (null) | (null) |

图 2：左外联接

要在 LINQ 中实现这一点，需要采用不同的方法。必须使用称为分组联接的操作，而不是常规联接：

```csharp
var query = from student in students
            join registration in registrations
            on student.Id equals registration.StudentId into registrationsForStudent
            from registrationForStudent in registrationsForStudent
            select new { student.Id, student.FirstName, student.LastName, registrationForStudent.CourseId, registrationForStudent.DateRegistered };
```

上述查询仍然是内联接，尽管它使用了分组联接。

与常规联接不同，最终投影不会访问原始第二个数据源中的项目。相反，它使用联接的中间结果（如 `into` 子句所声明）中的项目，该联接将第二个数据源中的项目拆分为单独的 `IEnumerable` 实例，每个实例仅包含与第一个数据源中特定项目匹配的内容。

所使用的方法在方法语法中更容易识别：

```csharp
var student = students.GroupJoin(registrations,
    student => student.Id,
    registration => registration.StudentId,
    (Student student, IEnumerable<Registration> registrationsForStudent) => new { student, registrationsForStudent })
    .SelectMany(studentWithRegistrations => studentWithRegistrations.registrationsForStudent,
        (studentWithRegistrations, registration) => new {
            studentWithRegistrations.student.Id,
            studentWithRegistrations.student.FirstName,
            studentWithRegistrations.student.LastName,
            registration.CourseId,
            registration.DateRegistered });
```

与 `Join` 方法不同，`GroupJoin` 方法中的投影委托（该方法的最后一个参数）接收来自第二个数据源的注册 `IEnumerable`，而不是单个注册。然后使用 `SelectMany` 方法调用展开该集合：

-   它的第一个参数用于将带有注册记录的学生（在 GroupJoin 投影中创建）投影为每个学生的独立注册记录集合。
-   第二个参数执行最终投影。对于每个学生，它的调用次数等于使用 `SelectMany` 方法第一个参数投影的嵌套集合中该学生的注册记录数量。此投影的第一个参数是 SelectMany 方法所操作的集合（GroupJoin 方法的结果）中的学生（包含其所有注册记录）。第二个参数是该学生注册记录嵌套集合中的一个注册记录。

分组联接的结果仍然包含第一个数据源中在第二个数据源中没有匹配注册记录的学生。它们仅在展开过程中被省略。为避免这种情况，可以在展开之前使用 DefaultIfEmpty 扩展方法，该方法会将空集合替换为仅包含一个 null 值项的集合：

```csharp
var query = from student in students
            join registration in registrations
            on student.Id equals registration.StudentId into registrationsForStudent
            from registrationForStudent in registrationsForStudent.DefaultIfEmpty()
            select new { student.Id, student.FirstName, student.LastName, registrationForStudent?.CourseId, registrationForStudent?.DateRegistered };
```

在此示例中，没有匹配注册记录的学生在 registration 变量中将具有 null 值。这就是我在投影委托中使用 null 条件运算符的原因。

使用方法语法时，可以使用完全相同的方法：

```csharp
var query = students.GroupJoin(registrations,
    student => student.Id,
    registration => registration.StudentId,
    (Student student, IEnumerable<Registration> registrationsForStudent) => new { student, registrationsForStudent })
    .SelectMany(studentWithRegistrations => studentWithRegistrations.registrationsForStudent.DefaultIfEmpty(),
        (studentWithRegistrations, registration) => new {
            studentWithRegistrations.student.Id,
            studentWithRegistrations.student.FirstName,
            studentWithRegistrations.student.LastName,
            registration?.CourseId,
            registration?.DateRegistered });
```

