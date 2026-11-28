

使用 Where 方法。不使用 select 关键字，而是使用 Select 方法。考虑这个基于关键字的查询：

```
var results = from o in objects
 where o.HP > 0
 orderby o.HP
 select o.HP / o.MaxHP;
```

使用方法调用语法，它看起来像这样：

```
var results = objects
 .Where(o => o.HP > 0)
 .OrderBy(o => o.HP)
 .Select(o => o.HP / o.MaxHP);
```

这些方法通常具有委托参数，因此 lambda 表达式很常见。从关键字转换为方法调用不应总是照搬。例如，虽然基于关键字的表达式必须以 select 结尾，即使只是 select o，方法调用语法不要求以 Select 结尾。你不需要编写 Select(o => o)。有些人更喜欢基于关键字版本的简洁性。其他人觉得方法调用更自然。还有些人会两者混合使用，具体取决于哪种对于特定查询看起来更简洁。你可以自己决定更喜欢哪种。

## 独特方法

方法调用语法可以完成关键字所能做的一切，此外还能完成一些没有对应关键字的操作。以下是其中一些最有用的方法。

### Count

允许你统计集合中的总项数，或满足特定条件的项数：

```
int totalItems = objects.Count();
int player10ObjectCount = objects.Count(x => x.PlayerID == 1);
```

### Any 和 All

Any 和 All 可以告诉你集合中是否有任意或所有元素满足某个条件：

```
bool anyAlive = objects.Any(y => y.HP > 0);
bool allDead = objects.All(y => y.HP == 0);
```

**Skip** 允许你跳过开头的几项，而 **Take** 允许你获取前几项并丢弃其余项：

```
var allButFirst = objects.OrderBy(m => m.HP).Skip(1);
var firstThree = objects.OrderBy(m => m.HP).Take(3);
```

### Average、Sum、Min 和 Max

允许你对项或项的某个属性进行数学运算：

```
int longestName = players.Max(p => p.UserName.Length);
int shortestName = players.Min(p => p.UserName.Length);
double averageNameLength = players.Average(p => p.UserName.Length);
int totalHP = objects.Sum(o => o.HP);
```

还有更多方法，当你想要探索它们时，可以使用 Visual Studio 的 IntelliSense 进行挖掘，看看有哪些可用内容（附加关卡 A）。

## 高级查询

少数查询表达式需要超出上述内容，但当你需要更复杂的操作时，查询表达式还有更多内容。本节将介绍我们已见过的子句的更高级用法，并探讨几种额外的子句类型。

让我们先补充一下 **from** 子句的另一个细节。如果你确定集合中的所有内容都是某种特定派生类型，可以直接指定该派生类型，使其成为后续子句中使用的类型。下面的代码假设所有游戏对象都是 **Ship** 类，结果将是 **IEnumerable<Ship>** 而不是 **IEnumerable<GameObject>**：

```
IEnumerable<Ship> ships = from Ship s in objects
select s;
```

如果你错了，它会抛出 **InvalidCastException**，因此你必须事先知道类型，或者先将其筛选为该类型。

这对应的方法调用语法是 **gameObjects.Cast<Ship>()**（如果你知道它们全是船）或 **gameObjects.OfType<Ship>()**（如果你不确定并想筛选出该类型的对象）。

### 多个 from 子句

查询表达式以 **from** 子句开头，但如果你想同时处理多个集合，可以有多个 **from** 子句。两个 **from** 子句允许我们查看每一对项的组合。如果 **GameObject** 具有 **CollidingWith(GameObject)** 方法，我们可以编写以下代码来获取所有碰撞（相交）对象的配对集合：

```
var intersections = from o1 in objects
                      from o2 in objects
                      where o1 != o2    // Don't compare an object to itself.
                      where o1.CollidingWith(o2)
                      select (o1, o2);
```

多个 **from** 子句可能会迅速导致性能问题。如果有 10 个游戏对象，我们将进行 10x10 或 100 次总比较。如果有 1000 个游戏对象，则将进行 1000x1000 或 1,000,000 次总比较。

### 连接多个集合

在其他情况下，你希望通过共同链接合并两个集合。与其查看一个集合中的每个项与第二个集合中的每个项的配对，我们只想看到彼此匹配的配对。在数据库领域，这称为 **join**。在我们的示例类中，**GameObject** 具有与 **Player** 的 **ID** 属性对应的 **PlayerID** 属性。我们可以通过查找与游戏对象关联的玩家并使用该玩家的颜色来确定游戏对象的颜色，方法是使用 **join** 子句：

```
var objectColors = from o in objects
                     join p in players on o.PlayerID equals p.ID
                     select (o, p.TeamColor);
```

**join** 子句引入第二个集合和第二个范围变量 **p**。在 **on** 之后，你可以指定用于确定配对的每个范围变量的哪个部分。顺序很重要。第一个集合的范围变量必须在等号之前；第二个集合的范围变量在等号之后。如果需要进行比较，允许使用更复杂的表达式。

join 子句会生成所有成功的配对。如果一个集合中的对象没有匹配项，它将不会出现在结果中。如果一个对象与另一个集合中的多个项配对，则每个配对都会出现。然而，在许多情况下，软件的其他部分会避免这种情况。例如，如果两个玩家具有相同的 ID，那么我们将从 join 子句中看到一个对象与两个玩家的配对。但我们通常会确保每个玩家的 ID 是唯一的。

一旦通过 join，你可以在子句中同时使用两个范围变量，因为它们属于同一对。

### let 子句

let 子句在查询表达式中间定义另一个变量，你可以在之后使用它。如果你需要反复使用某个计算，这个子句非常有用：

```
var statuses = from o in objects
    let percentHealth = o.HP / o.MaxHP * 100
    select $"{o.ID} is at {percentHealth}%";
```

### 续延子句

select 子句通常结束查询表达式，但你可以使用 into 子句（也称为续延子句）继续。这个子句引入一个新的范围变量，并在前一个表达式的基础上开始一个新的查询表达式：

```
var deadStrongObjectIDs = from o in objects
    where o.MaxHP > 50
    select (o.ID, o.HP, o.MaxHP, o.HP / o.MaxHP)
    into objectHealth
    where objectHealth.HP == 0
    select objectHealth.ID;
```

原始范围变量在 into 之后不可访问。本质上，一个新的查询表达式已经开始。有些人会调整空白字符以使其在视觉上更加突出：

```
var deadStrongObjectIDs = from o in objects
    where o.MaxHP > 50
    select (o.ID, o.HP, o.MaxHP, o.HP / o.MaxHP)
    into objectHealth
    where objectHealth.HP == 0
    select objectHealth.ID;
```

或者，你也可以将其写成两个独立的语句：

```
var strongObjects = from o in objects
    where o.MaxHP > 50
    select (o.ID, o.HP, o.MaxHP, o.HP / o.MaxHP);
var deadObjectIDs = from s in strongObjects
    where s.HP == 0
    select s.ID;
```

### 分组

group by 子句将项分组。它是结束查询表达式的第二种方式。以下将按拥有玩家对所有对象进行分组：

```
IEnumerable<IGrouping<int, GameObject>> groups = from o in objects group o by o.PlayerID;
```

注意返回类型。结果是一个分组集合。`IGrouping<TKey, TElement>` 接口扩展了 `IEnumerable<TElement>`，并附加了共享键。在这里，键是玩家 ID，集合中的项将是属于该玩家的所有对象。

`group by` 子句包含两个表达式。第一个（上面代码中的 `o`）确定每个组的最终元素。第二个（上面代码中的 `o.PlayerID`）确定每个组的共享键是什么。两者都可以根据需要尽可能复杂。

### 组合连接

最后一种子句类型是 *组合连接*，它结合了分组和连接的元素。这些子句可能非常复杂，由许多各自可能很复杂的部分组成。一种可能需要组合连接的情况是，如果你想要每个玩家及其拥有的对象。简单的分组不够，因为没有游戏对象的玩家根本不会形成一个组。简单的连接也不够，因为它不执行分组。

组合连接的开始与简单连接相同，然后包含一个 **into**：

```
var playerObjects = from p in players join o in objects on p.ID equals o.PlayerID into ownedObjects select (Player: p, Objects: ownedObjects);
```

```
foreach (var playerObjectSet in playerObjects) {
    Console.WriteLine($"{playerObjectSet.Player.UserName} has the following:");
    foreach (var gameObject in playerObjectSet.Objects)
        Console.WriteLine(gameObject.ID);
}
```

与第一个集合中的对象关联的第二个集合中的所有项都被打包到一个新的 `IEnumerable<T>` 中，并赋予新名称（`ownedObjects`）。即使该集合为空，你也会得到一个结果。

上述代码将玩家与其对象组合在一个元组中并显示结果。

即使是简单的组合连接也常常很复杂；在构建它们时，请尽量保持易于理解。

## 延迟执行

数组和列表将数据存储在内存中。相比之下，查询表达式不需要立即计算所有结果。查询表达式几乎就像定义生成项的机器或装配线，而不实际创建它们。相反，结果是逐步构建的，仅在需要下一项时才构建。这种方法称为 *延迟执行*。

延迟执行的好处是它对内存很友好。如果你有大量的项需要筛选，它们不需要全部放入数组中才能使用。你可以一次查看一项。如果在只查看几项后就找到了所需内容，其余项根本不需要计算并放入内存中。

