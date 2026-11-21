

IdentifyConflicts(user, version[user]);
    version = version.Override(user, Repository.currentRevision);
}
}

Commit 操作会检查更新冲突，并将用户标记为“pending”。这将允许两种可能的操作之一完成：MustResolve 和 CommitComplete。

## MustResolve 操作

客户端提交更改的请求只有在没有冲突时才能传播到仓库。

```
partial static class User
{
    static Set<Set<string>> ResolveSets()
    {
        Set<Set<string>> result = Set<Set<string>>.EmptySet;
        foreach (string user in Users())
        {
            if (commitPending.Contains(user))
            {
                Set<string> fileConflicts = FileConflicts(user);
                if (!fileConflicts.IsEmpty)
                    result = result.Add(fileConflicts);
            }
        }
        return result;
    }

    static Set<string> FileConflicts(string user)
    {
        Set<string> result = conflicts[user];

        foreach (Pair<string, Op> revision in revisions[user])
        {
            string file = revision.First;
            Op op = revision.Second;

            if (version[user] < Repository.FileVersion(file) &&
                Repository.FileExists(file) &&
                op != Op.Delete)
                result = result.Add(file);
        }
    }
}
return result;
}

static bool MustResolveEnabled(string user, Set<string> files)
{
    return IsUser(user) && CommitPending(user) &&
        !files.IsEmpty && Object.Equals(files,
            FileConflicts(user));
}

[Action]
static void MustResolve([Domain("Users")] string user,
    [Domain("ResolveSets")] Set<string> files)
{
    commitPending = commitPending.Remove(user);
    IdentifyConflicts(user, version(user));
    version = version.Override(user, Repository.currentRevision);
}
}
```

## Resolve 操作

Resolve 操作用于协调本地编辑的文件版本与服务器上并行更新之间的差异。当然，在模型中我们不处理文件的实际内容；相反，我们检查必须发生的条件，以便 resolve 操作能够执行。

```
partial static class User
{
    static bool ResolveEnabled(string user, string file)
    {
        return (CanStep(user) && conflicts[user].Contains(file));
    }

    [Action]
    static void Resolve([Domain("Users")] string user, string file)
    {
        Set<string> remainingFiles = conflicts[user].Remove(file);
        conflicts = conflicts.Override(user, remainingFiles);
    }
}
```

## CommitComplete 操作

如果 Commit 操作正在挂起且没有冲突，则仓库可以合并提议的更改。成功的更新由 CommitComplete 操作表示。

```
partial static class User
{
    static Set<int> NextVersion()
    {
        return new Set<int>(Repository.currentRevision,
            Repository.currentRevision + 1);
    }

    static bool CommitCompleteEnabled(string user, int newVersion)
    {
        return IsUser(user) && CommitPending(user)
            && conflicts(user).IsEmpty
            && newVersion == (revisions[user].IsEmpty
            ? Repository.currentRevision
            : (Repository.currentRevision + 1));
    }

    [Action]
    static void CommitComplete([Domain("Users*")] string user,
        [Domain("NextVersion*")] int newVersion)
    {
        Map<string, Op> userRevisions = revisions[user];

        version = version.Override(user, newVersion);
        revisions = revisions.Override(user, Map<string, Op>.EmptyMap);
        commitPending = commitPending.Remove(user);
        Repository.Commit(user, "Check in", userRevisions);
    }
}
```

在后续章节中，我们将展示如何使用修订控制系统的模型来预测行为。目前，让我们仅考虑一个场景。

如果你查看上面第 10.4.1 节中给出的场景，可能会注意到用户 bob 有其他解决冲突的方式。我们可以使用模型来枚举可能出现的结果。这些结果在图 10.1 中显示。该

![](img/7e12713effe728945bb223d2587b52e8_198_0.png)

图 10.1. 修订控制系统：解决。

图以场景中的 CommitComplete("alice", 2) 操作开始，并显示用户 bob 的所有可能完成情况。

## 10.5 练习

- 1. .NET 数组与 Sequence 有何不同之处？

- 2. 对象图是由值之间的关系产生的有向图，可能包含环。例如，面向对象程序中对象的实例字段表示一个对象图。如何使用本章描述的数据类型表示循环对象图？

- 3. 扩展仓库控制系统以考虑分支。分支将仓库的源文件划分为独立更新的分支。

## II 分析具有复杂状态的系统

在第 6 章中，我们了解到一种称为探索的技术可以枚举有限模型程序的可能状态和转换。我们了解到探索如何将模型程序“展开”为相应的有限状态机。我们展示了有限状态机如何用于安全性和活性分析，以及用于生成覆盖所有模型行为的测试用例。

在第 7 章中，我们展示了将探索限制在感兴趣场景中的技术。这使我们可以选择要探索的行为方面，而不必始终考虑完整的可能性空间。

在本章中，我们将展示这些思想如何应用于具有更多（甚至无限）状态和转换数量的模型程序。我们还将介绍一些处理大型搜索空间的其他技术。阅读这些技术后，您甚至可能受到启发，发明一些属于自己的技术。

## II.1 可探索的模型程序

如果每个操作参数的域都是“可枚举的”（可行地枚举所有值），则我们称模型程序是*可探索的*。¹ 您可能记得从第 10.1 节，模型程序可能以多种方式“庞大”。状态数量可能很大，或者转换数量可能很大，或者两者皆然。

考虑使用模块算法递增计数器的模型程序：

```
namespace Counter
{
    static class Contract
```
{
    static int counter = 0;

    [Action]
    static void ModularIncrement(int x)
    {
        counter = (counter + x) % 5;
    }
}
```

这个模型程序不可探索，因为参数 x 可能采取“无限”（非常大）数量的值。我们有时将这样的模型程序称为契约模型程序，因为它定义了系统的所有可能行为，即使这些行为太复杂，无法编码为有限状态机。事实上，许多契约模型程序都不可探索。

思考问题后，我们可能会说，仅使用五个输入值 0、1、2、3 和 4 来探索 Counter 模型程序就足够了。我们可以这样证明：这些值代表典型输入，并且在检查逻辑后，我们发现其他值不会产生额外的状态。

如果我们愿意以这种方式限制分析范围，则可以使用在第 81 页介绍的 Domain 特性来创建一个分支有限的模型程序：

```
namespace Counter
{
    static class Contract
    {
        static int counter = 0;

        static readonly Set<int> inputs = new Set<int>(0, 1, 2, 3, 4);

        [Action]
        static void ModularIncrement([Domain("inputs")] int x)
        {
            counter = (counter + x) % 5;
        }
    }
}
```

添加 Domain 特性使我们得到一个在每个状态中具有五个可能操作的可探索模型程序。² 不幸的是，这种方法引入了一个新问题。What

¹ 与前几章一样，我们使用“可枚举的”来表示在计算上可行地枚举所有值的情况。尽管 32 位整数的数量是固定的，但在探索过程中我们不认为枚举所有 32 位整数是可行的。

² 尽管我们在本示例中未使用它，但可以使域依赖于当前状态。为此，您只需将域作为引用一个或多个状态变量以计算所返回值集的静态方法即可。

