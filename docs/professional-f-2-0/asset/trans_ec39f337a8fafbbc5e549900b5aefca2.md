

@firstname 字面量是参数将要放置的占位符。使用参数的这种方法很重要，因为如果没有它们，SQL 注入漏洞几乎总会被引入：

```
use command = new SqlCommand("select firstname, lastname from person where firstname = ' + firstname, connection)
```

如果用户决定耍聪明，提交一个为 '; drop database 的 firstName，想象可能会出现一些严重问题，这绝非危言耸听！

当查询和占位符到位后，可以添加参数：

```
let parameter = new SqlParameter("firstName",firstname)
do command.Parameters.Add parameter |> ignore
```

## 插入、更新和删除

使用相同的命令和参数概念，下一步是实现其他三个主要数据库操作。以下代码演示了如何在绝大多数数据库中执行这些操作：

![](img/1a8325e3442402ea66a50047eacf6e46_294_0.png)

```
let doCreateUpdateDelete() =
    use connection =
        new SqlConnection("Server=localhost;Integrated security=SSPI;database=DemoData")
        connection.Open()

    //create
    use createCommand =
        new SqlCommand("insert into person (firstname,lastname) values (@firstname,@lastname)", connection)
    let firstNameParameterCreate = new SqlParameter("@FirstName", "Aaron")
    let lastNameParameterCreate = new SqlParameter("@LastName", "Erickson")
    do createCommand.Parameters.Add firstNameParameterCreate |> ignore
    do createCommand.Parameters.Add lastNameParameterCreate |> ignore
    do createCommand.ExecuteNonQuery() |> ignore

    //update
    use updateCommand =
        new SqlCommand("update person set firstname=@firstname, lastname=@lastname where id=@id", connection)
    let firstNameParameterUpdate = new SqlParameter("@FirstName", "Not")
    let lastNameParameterUpdate = new SqlParameter("@LastName", "Sure")
    let idParameterUpdate = new SqlParameter("@id", 42)
    do updateCommand.Parameters.Add firstNameParameterUpdate |> ignore
    do updateCommand.Parameters.Add lastNameParameterUpdate |> ignore
    do updateCommand.Parameters.Add idParameterUpdate |> ignore
    do updateCommand.ExecuteNonQuery() |> ignore

    //delete
    use deleteCommand = new SqlCommand("delete person where id=@id", connection)
    let idParameterDelete = new SqlParameter("@id", 42)
    do deleteCommand.Parameters.Add idParameterDelete |> ignore
    do deleteCommand.ExecuteNonQuery() |> ignore
```

读取示例与这些示例之间的唯一区别在于使用 .ExecuteNonQuery()，这是使用 ADO.NET 执行不从数据库返回记录的操作的标准方法。除此之外，将参数插入标准 SQL 查询的完全相同的技术适用。

然而，在任何语言中使用原生 ADO.NET（包括 F#）一个引人注目的地方是，完成本质上非常简单的任务所需的代码量非常大。当人们考虑到 Microsoft TrueSkill 系统的整个代码库大约只有 100 行 F# 代码时，用 15 行代码来完成三个简单的操作似乎过于繁琐。幸运的是，有基于 ADO.NET 构建的框架来帮助处理这种复杂性。

## F# 与对象关系映射

对于对原生 ADO.NET 的冗长感到沮丧的人来说，寻求缓解的第一个地方可能是外面许多对象/关系映射层，例如 NHibernate 或 Microsoft Entity Framework。尽管在 Ted Neward 的著名文章《计算机科学的越南战争》（http://blogs.tedneward.com/2006/06/26/The-Vietnam+Of+Computer+Science.aspx）中得出了普遍结论，但在许多情况下，ORM 对于许多类型的问题都是一个很好的解决方案。

你需要记住 ORM 中的 'O' 代表什么——即它期望对象。当然，对象往往具有一种通常被假定为可变的状态。此外，大多数 ORM 要求属性为虚拟属性，以便可以重写其实现来执行诸如惰性加载之类的操作。

以下是本章前面示例中 Person 记录的典型实现，如果你打算将其与 NHibernate 一起使用：

![](img/1a8325e3442402ea66a50047eacf6e46_295_0.png)

```
type NHPerson() = class
    let mutable _id : int = 0
    let mutable _firstName : string = ""
    let mutable _lastName : string = ""

abstract Id : int with get, set
default x.Id with get() = _id and set(v) = _id <- v

abstract FirstName : string with get, set
default x.FirstName with get() = _firstName and set(v) = _firstName <- v

abstract LastName : string with get, set
default x.LastName with get() = _lastName and set(v) = _lastName <- v
end
```

代码片段 NHibernateExample.fs

Entity Framework v4（支持 POCO 对象的第一个版本）的情况也非常相似，唯一的重要区别是不需要为不会被惰性加载的属性进行抽象声明。几乎所有 ORM 都有一种或另一种“特殊操作”，需要对对象执行这些操作才能与 ORM 配合工作。

无论哪种情况都存在问题。大多数 ORM 系统依赖于可变性。ORM 系统用于对象构建的内部机制通常类似于：

- 1. 创建对象，通常通过无参数构造函数。
- 2. 根据配置文件映射设置属性——或者也许是一种类似 FluentNhibernate 的基于流畅约定的映射。
- 3. 使用动态代理机制，拦截对惰性加载属性的访问，提交额外查询以加载所述属性。

如前所述，F# 程序通常避免可变性。如果允许可变性的唯一原因是为了支持 ORM，则尤其如此。如果我们考虑 F# 的原因之一是要摆脱可变性，那么为了让 ORM 工作而引入它实际上是一步倒退。一般来说，除非有外部定义的要求必须使用 ORM，否则我们建议软件开发人员避免在 F# 中使用 ORM 技术。

## 介绍 F# Active Record (FAR)

F# Active Record (FAR) 是我创立的一个开源项目，它使得可以获得类似 ORM 的功能，但采用的是“约定优于配置”的方式，同时拥抱一种更符合 F# 惯用法的方法。

FAR 的理念是使从数据库行到 F# 记录的映射变得极其简单，同时保持函数式编程风格。它并非设计用于涵盖我们可能想要与数据库进行的所有操作。事实上，它倾向于简单性，省略边缘情况功能，以使包含的功能非常强大且可预测。

## 读取数据

例如，请考虑以下 Person 记录定义：

```
type Person = {Id:int;FirstName:string;LastName:string;Age:int}
```

填充 Person 对象序列的代码应该类似于这样：

```
use context = new ForSqlContext ("SomeConnectionString")
let people = context.SequenceFrom<Person> ()
```

在这种情况下，people 现在是一个 seq<Person>，后续 F# 代码可以对其进行操作。假设目标数据库中有一个与 Person 类型名称匹配的表名，并且该表中有与 Id、FirstName、LastName 和 Age 记录属性对应的列。只要类型名称与表名匹配、属性名称与列名匹配的约定成立，这种方法就有效。虽然这显然不能在所有情况下都适用，但在大量情况下它是适用的。正是在这些可以维持约定的情况下，这种方法可以导致系统中映射代码数量的急剧下降。

有关“约定优于配置”的更多信息，请参见 http://en.wikipedia.org/wiki/Convention_over_configuration。

在 Person 表行数较少的情况下，这种方法效果特别好。对小集进行过滤，只需将带有适当谓词的 Seq.filter 应用于以下结果即可。

谓词是一个返回 true 或 false 的函数。在此上下文中，过滤谓词需要以我们要过滤的类型的一个参数开头，并解析为布尔值：

```
let me = people |> Seq.filter (fun p -> p.FirstName = "Aaron" )
```

然而，这不是一种可扩展的方法。如果 people 更像是美国社会保障数据库中的人员列表，而不是小公司的员工列表，那么将该序列从数据库加载到内存中进行分析并不是最具可扩展性的方法。

## 查询数据

为了不必将所有记录加载到内存中，需要一种方法可以轻松地告诉系统，谓词（即指定 p -> p.FirstName = "Aaron" 的部分）应该在数据库中分析。使用 FAR，执行此操作的技术如下：

```
use context = new ForSqlContext ("SomeConnectionString")
let me = context.SequenceFrom<Person>( <@ fun p -> p.FirstName = "Aaron" @> )
```

与前一个版本相比，请注意两个关键区别。第一个是谓词被传递给了上下文对象的 SequenceFrom 方法。该方法的目的是分析传入的谓词，将该谓词转换为将用于数据库管理系统查询的适当原始 SQL 代码，并以类似于无参数且仅返回所有内容的 SequenceFrom 版本的方式检索结果。

另一个关键区别是谓词被引用了（使用 <@ @> 语法）。在此情况下，引用谓词是必要的，因为 SequenceFrom 方法需要分析谓词以对其求值，并生成最终将针对数据库运行的数据库查询。请记住，引用的关键原因之一是“以其他方式”执行代码。在这种情况下，希望针对数据执行谓词。为了实现这一点，谓词必须转换为在查询发生位置有用的形式，而查询发生的位置恰好是在数据库中，而不是在 F# 中。

## 添加数据

在数据库中创建新记录几乎和读取它们一样简单：

```
type Person = {Id:int;FirstName:string;LastName:string;Age:int}
type Cat = {PetName:string;Color:string;IsCute:bool;IsMean:bool}
```

```
[<Test>]
```

```
static member TestReadPeopleAndPets =
```

```
use context = new ForSqlContext ("SomeConnectionString")
do context.Create (Id=1;FirstName="Aaron";LastName="Erickson";Age=37) |> ignore
do context.Create (Id=2;FirstName="Erin";LastName="Erickson";Age=34) |> ignore
do context.Create (Id=3;FirstName="Adriana";LastName="Erickson";Age=13) |> ignore
do context.Create (Id=4;FirstName="Matthew";LastName="Erickson";Age=8) |> ignore
```

