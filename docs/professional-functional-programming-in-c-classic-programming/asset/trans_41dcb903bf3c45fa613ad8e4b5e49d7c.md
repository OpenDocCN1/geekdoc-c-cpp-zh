

## 应用函数式模块化

### 本章内容

- 运行 SQL 查询的函数式方法

许多描述特定函数式编程技术的章节都有其自身的示例说明，以及使用这些技术的实际操作。这些技术的性质使得编写出对大多数读者都有用且有意义的示例变得有些复杂——这几乎就像在描述 C# 中的 `for` 语句，并试图列出你可以用它实际做的所有事情一样。可能性太多，以至于坚持使用基本的、通用的、适用于尽可能广泛场景的示例似乎更有价值。

尽管如此，本章提供了一个使用函数式模块化技术来实现某些实际功能的示例。希望这能作为额外的思考素材，为你自己的创造力再添动力。

### 从应用程序执行 SQL 代码

本示例涉及从应用程序执行一些 SQL 代码的简单场景——例如，生成一些默认数据。你可能在许多应用程序中看到类似这样的代码：

```csharp
static void FillDatabase() {
    using (var conn = new SqlCeConnection(DBCONNSTR)) {
        conn.Open();
        try {
            using (var trans = conn.BeginTransaction()) {
                ExecuteSql(trans, "create table people(id int, name ntext)");
                trans.Commit();
            }

            using (var trans = conn.BeginTransaction()) {
                ExecuteSql(trans, "insert into people(id, name) values(1, 'Harry')");
                ExecuteSql(trans, "insert into people(id, name) values(2, 'Jane')");
                ExecuteSql(trans, "insert into people(id, name) values(3, 'Willy')");
                ExecuteSql(trans, "insert into people(id, name) values(4, 'Susan')");
                ExecuteSql(trans, "insert into people(id, name) values(5, 'Bill')");
                ExecuteSql(trans, "insert into people(id, name) values(6, 'Jemima')");
                ExecuteSql(trans, "insert into people(id, name) values(7, 'John')");
                ExecuteSql(trans, "insert into people(id, name) values(8, 'Anne')");
                ExecuteSql(trans, "insert into people(id, name) values(9, 'Bob')");
                ExecuteSql(trans, "insert into people(id, name) values(10, 'Mary')");

                trans.Commit();
            }
        }
        finally {
            conn.Close();
        }
    }
}
```

许多程序员可能会觉得这有点不整洁，并会考虑重构代码，创建一个实用方法来执行插入语句，只需提供事务、ID 和正在创建的记录的名称作为参数即可。这通常与你使用某种数据层框架，或者可能使用对象/关系映射工具包时可以免费获得的抽象相同。

从函数式编程的角度来看，在执行这样的简单重构时，有一点值得牢记：除非新成员不仅对正在重构的函数有益，也对其他代码有益，否则不应在比函数本身更大的作用域中引入它们。换句话说，虽然你知道在数据初始化过程中多次使用了一个辅助函数，但你目前并不知道你的应用程序中任何其他代码是否也会从同一个辅助函数中受益。考虑在你自己的作用域内进行模块化，而不是超出它。

基于这些考虑，你可能希望将代码重写如下：

```csharp
static void FillDatabase2() {
    using (var conn = new SqlCeConnection(DBCONNSTR)) {
        conn.Open();

        try {
            using (var trans = conn.BeginTransaction()) {
                ExecuteSql(trans, "create table people(id int, name ntext)");
                trans.Commit();
            }

            using (var trans = conn.BeginTransaction()) {
                Action<SqlCeTransaction, int, string> exec = (transaction, id, name) =>
                    ExecuteSql(transaction, String.Format(
                    "insert into people(id, name) values({0}, '{1}')", id, name));
                exec(trans, 1, "Mary");
                exec(trans, 2, "Nancy");
                exec(trans, 3, "Willy");
                exec(trans, 4, "Susan");
                exec(trans, 5, "Bill");
                exec(trans, 6, "Jennifer");
                exec(trans, 7, "John");
                exec(trans, 8, "Anna");
                exec(trans, 9, "Bob");
                exec(trans, 10, "Mary");
                trans.Commit();
            }
        }
        finally {
            conn.Close();
        }
    }
}
```

代码片段 Program.cs

现在，一个辅助函数正作为一个简单的 Lambda 表达式构建，实现方式与之前概述的完全一样。模块化发生在函数级别，因此你此刻所需的精确实现被变为可重用，但外部作用域不会因你的更改而被扩展或可能被污染。

### 以偏函数应用和预计算为重点重写函数

然而，这看起来并非终点。对你新创建的函数的单独调用仍有些冗余，因为它们在每一行都接受 `trans` 参数。同样，从函数式编程的角度来看，偏函数应用和预计算浮现在脑海中，你可能会发现自己将函数重写如下：

```csharp
static void FillDatabase() {
    using (var conn = new SqlCeConnection(DBCONNSTR)) {
        conn.Open();
        try {
            using (var trans = conn.BeginTransaction()) {
                ExecuteSql(trans, "create table people(id int, name ntext)");
                trans.Commit();
            }
            using (var trans = conn.BeginTransaction()) {
                var exec =
                (Func<SqlCeTransaction, Func<int, Action<string>>>
                (transaction => id => name =>
                ExecuteSql(transaction, String.Format(
                "insert into people(id, name) values({0}, '{1}')", id, name))))
                (trans);

                exec(1)("Harry");
                exec(2)("Jane");
                exec(3)("Willy");
                exec(4)("Susan");
                exec(5)("Bill");
                exec(6)("Jennifer");
                exec(7)("John");
                exec(8)("Anna");
                exec(9)("Bob");
                exec(10)("Mary");

                trans.Commit();
            }
        }
        finally {
            conn.Close();
        }
    }
}
```

代码片段 Program.cs

这一次，Lambda 函数以柯里化格式创建，然后对 `trans` 参数进行偏函数应用。不幸的是，由于之前讨论过的类型推断系统的缺陷，必须放置一个显式转换才能被 C# 编译器接受，甚至需要显式提及 `SqlCeTransaction` 类型，尽管最终的结果函数 `exec` 不再具有此类型的参数。编译器还坚持要求非常清晰地使用括号。

此示例作为一个可能的演进步骤被包含在内，尽管这并不是此时应该真正采取的一步。它展示了多么容易“走火入魔”，因为 `exec` 辅助函数的完全柯里化导致了复杂的签名和复杂的单独调用。相反，这里有一个更合理的最终建议：

![](img/19ce05d83a9118fa54c72204e3284ad6_263_0.png)

```csharp
static void FillDatabase4() {
    using (var conn = new SqlCeConnection(DBCONNSTR)) {
        conn.Open();
        try {
            using (var trans = conn.BeginTransaction()) {
                ExecuteSql(trans, "create table people(id int, name ntext)");
                trans.Commit();
            }
            using (var trans = conn.BeginTransaction()) {
                Action<int, string> exec = (id, name) =>
                ExecuteSql(trans, String.Format(
                "insert into people(id, name) values({0}, '{1}')", id, name));

                exec(1, "Mary");
                exec(2, "Jane");
                exec(3, "Willy");
                exec(4, "Susan");
                exec(5, "Bill");
                exec(6, "Jennifer");
                exec(7, "John");
                exec(8, "Anna");
                exec(9, "Bob");
                exec(10, "Mary");

                trans.Commit();
            }
        }
        finally {
            conn.Close();
        }
    }
}
```

这种更简单的方法有几个优点。首先，它简短——是所提及选项中最短的。其次，它不使用柯里化格式，从而简化了 C# 中的调用语法。第三，它直接使用闭包来保持事务参数可用。之前的示例在该参数上走得太远了——因为该函数仅用于本地复用，根本不需要事务参数。

总体而言，这是一个在日常编码中可应用形式的函数式模块化的有趣示例。

### 总结

本章展示的函数式技术尤其有趣，因为它们处于一个“甜点区”，使其适用于许多日常场景。这些技术使用的语法不像某些更极端场景所倾向于使用的那样晦涩，也不需要进行重大的算法重新思考。你可以在任何程序代码中找到此类技术的应用。

