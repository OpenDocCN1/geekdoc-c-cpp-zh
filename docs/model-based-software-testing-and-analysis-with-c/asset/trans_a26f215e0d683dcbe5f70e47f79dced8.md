

### 10.3.5 包或多重集

包（或称多重集）是可能包含重复元素的无序集合。与集合不同，一个元素可以在包中出现多次。包是不可变值，但你可以通过并集和交集等操作构造新包。

附录 A.2.6 列出了 NModel 库提供的包操作。与集合一样，包是无序的。如果两个包包含相同元素且出现次数相同，则它们相等。给定元素的出现次数称为其重数。

包作为一种抽象序列顺序的方式很有用，同时仍允许重复值。

例如，你可以使用包来建模引用计数。在引用计数中，操作会根据引用数量跟踪元素是否可以被删除。

```
static class ReferenceCounting
{
    static Bag<string> references = Bag<string>.EmptyBag;
    static Set<string> allocated = Set<string>.EmptySet;

[Action]
static void AddReference(string obj)
{
    references = references.Add(obj);
    allocated = allocated.Add(obj);
}

static bool RemoveReferenceEnabled(string obj)
{
    return references.Contains(obj);
}

[Action]
static void RemoveReference(string obj)
{
    references = references.Remove(obj);
}

static bool DeleteObjectEnabled(string obj)
{
    return allocated.Contains(obj) && !references.Contains(obj);
}

[Action]
static void DeleteObject(string obj)
{
    references = references.Remove(obj);
}
}
```

如果你探索这个模型程序，会发现以下两个跟踪会导致相同的最终状态：

| 跟踪 1 | 跟踪 2 |
|---|---|
| AddReference("objA") | AddReference("objA") |
| RemoveReference("objA") | AddReference("objA") |
| AddReference("objA") | RemoveReference("objA") |
| RemoveReference("objA") | RemoveReference("objA") |
| DeleteObject("objA") | DeleteObject("objA") |

### 创建包

创建新包的最简单方法是在构造函数中列出元素。参数出现的顺序无关紧要，重复项将按其出现次数使用：

```
Bag<string> cities = new Bag<string>("Athens", "Rome", "Athens",
"Paris", "New York", "Seattle");
Assert.AreEqual(cities.Count, 6);
```

你也可以从 IEnumerable 对象创建包：

```
static Bag<string> ConvertToBag(IEnumerable<string> list)
{
    return new Bag<string>(list);
}
```

与集合一样，包实现了 IEnumerable 接口，因此可以进行迭代。如果一个元素在包中出现多次，迭代将多次包含它。如果你想访问包中找到的唯一值，可以使用 Keys 属性。

对包的迭代按任意顺序进行。

### 包属性和查询

包支持所有集合操作。这些操作的行为与集合类似，只是会尊重重数。例如，包的 `Union` 操作会将每个元素的重数相加。

包有一些集合上没有的操作。例如，你可以使用 `CountItem` 方法查找包中元素的重数。你可以使用 `CountUnique` 属性查找包中不同元素的数量。`Count` 属性返回元素总数，包括重复项。

### 10.3.6 对和三元组

_对_ 是包含两个元素的数据记录。对是具有结构相等性的不可变值。

```
Pair<int, string> nameId = new Pair<int, string>(1, "Alice");
Assert.AreEqual(nameId.First, 1);
Assert.AreEqual(nameId.Second, "Alice");
```

对的构造函数将配对值作为其参数。属性 `First` 和 `Second` 提供对对内容的访问。

_三元组_ 是包含三个元素的数据记录。与对一样，三元组是具有结构相等性的不可变值。

```
Triple<int, string, double> nameIdPay =
    new Triple<int, string, double>(1, "Alice", 2000.0);
Assert.AreEqual(nameIdPay.First, 1);
Assert.AreEqual(nameIdPay.Second, "Alice");
Assert.AreEqual(nameIdPay.Third, 2000.0);
```

三元组的构造函数将三个值作为其参数。属性 `First`、`Second` 和 `Third` 提供对数据记录内容的访问。

对和三元组与集合、映射、序列和包配合良好。例如，一组对表示一个 _二元关系_。二元关系在实体之间具有动态关系的系统中经常出现。

## 10.4 案例研究：修订控制系统

本节介绍了一个修订控制系统的案例研究，该系统使用了前几节中介绍的一些数据类型。

_修订控制系统_ 是一种分布式软件应用程序，帮助程序员在共同的代码基础上协作。每个用户编辑仓库中源文件的 _本地副本_。对本地副本所做的更改仅在用户提交更改时才会影响源代码的全局仓库。更改始终作为原子事务应用。

修订控制系统的一个重要功能是处理冲突，即两个用户对同一源文件进行了同时更新的情况。系统提供识别冲突并允许用户选择如何解决它们的操作。

在我们的案例研究中，我们没有模拟任何特定的修订控制系统；相反，我们抽象了典型修订控制系统中常见的功能。如果你想将模型与实现进行比较，你可能想查看作为开源提供的 Subversion 修订控制系统。

### 10.4.1 动作词汇

我们将修订控制系统视为具有以下用户动作词汇的模型程序：

- Synchronize 将给定客户端的本地副本更新为包含全局仓库中的最新修订。但是，更改的文件不会被覆盖；相反，它们将被标记为在提交前需要解决的冲突。
- Edit 表示客户端对仓库本地视图中的文件更改。
- Revert 撤销先前的编辑，将文件状态恢复为上次 Synchronize 操作的版本。
- Commit 将本地文件更改传播到全局仓库。
- Resolve 调和文件本地版本与另一用户对全局仓库所做的并行更改之间的冲突。在一组更改可以传播到全局仓库之前，必须解决所有带有冲突的文件。

服务器有两个动作，表示服务器对客户端提交更改请求的可能响应：

- MustResolve 在针对具有未解决文件冲突的客户端的 Commit 动作后发生。不会对全局仓库进行任何更改。
- CommitComplete 在更改已成功传播到仓库时发生。

以下是两个客户端示例会话的跟踪。

```
Synchronize("alice")
Edit("alice", "file1", Op("Add"))
Commit("alice")
CommitComplete("alice", 1)
Synchronize("bob")
Edit("bob", "file1", Op("Change"))
Edit("alice", "file1", Op("Change"))
Commit("alice")
CommitComplete("alice", 2)
Commit("bob")
MustResolve("bob", Set<string>("file1"))
Resolve("bob", "file1")
Commit("bob")
CommitComplete("bob", 3)
```

此跟踪显示了一个场景，其中客户端 alice 将名为 file1 的文件添加到仓库并提交她的更改。客户端 bob 与仓库同步并开始编辑 file1。与此同时，Alice 编辑 file1 并提交她的更改。

当客户端 bob 提交时，系统会告诉他有一个需要解决的冲突。他使用 Resolve 动作解决冲突并再次提交。系统用 CommitComplete 响应，表明更改已合并到仓库。仓库递增其全局修订号，并在 CommitComplete 动作中报告它。

### 10.4.2 状态和派生状态

我们引入了足够的状态，以准确确定系统的哪些跟踪是可能的，哪些不是。为了便于理解，我们可以将状态分为仓库的状态和仓库用户的状态。

### 全局版本

```
namespace RevisionControl
{
    partial static class Repository
    {
        public static int currentRevision = 0;
    }
}
```

在 C# 中，关键字 partial 可用于将类定义拆分为多个块。我们在此使用它来指示，由解释文本分隔的代码块都属于同一个类。

修订控制系统的状态包括全局版本号 currentRevision。这表示任何更改已提交到仓库的次数。

