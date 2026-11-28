

## AND、OR 和非模式

如果你需要一个组合多个子模式的模式，可以使用 **与** 和 **或**，它们的工作方式类似于布尔逻辑中的 **&&** 和 **||** 运算符。例如，如果我们想为既是古龙又是成年龙的龙加分，我们在嵌套属性模式中使用 **或**：

```
Dragon { LifePhase: LifePhase.Adult or LifePhase.Ancient } => 100,
```

这样我们就不需要写出两个完全不同的 switch 分支了。

假设我们想给短蛇（长度小于 2）1 分，中等蛇（长度在 2 到 5 之间）3 分，长蛇（长度大于 5）7 分。我们可以这样做：

```
Snake { Length: < 2 } => 1,
Snake { Length: >= 2 and <= 5 } => 3,
Snake { Length: > 5 } => 7,
```

**非** 模式会否定其后的模式。以下匹配任何非幼龙：

```
Dragon { LifePhase: not LifePhase.Wyrmling } => 50,
```

## 位置模式

_位置模式_ 在基于多个值做决策时很有用。我们的怪物评分问题只涉及单个对象，所以让我们换一个问题：决定谁赢得了一场石头剪刀布游戏。

假设我们有以下两个枚举，一个表示玩家的选择，另一个表示游戏的结果：

```
public enum Choice { Rock, Paper, Scissors }
public enum Player { None, One, Two }
```

我们想要创建一个 **DetermineWinner** 方法，在给出玩家选择时告诉我们哪个玩家赢了。

使用位置模式，我们可以对多个项目进行 switch：

```
Player DetermineWinner(Choice player1, Choice player2)
{
    return (player1, player2) switch
    {
        (Choice.Rock, Choice.Scissors) => Player.One,
        (Choice.Paper, Choice.Rock) => Player.One,
        (Choice.Scissors, Choice.Paper) => Player.One,
        (Choice a, Choice b) when a == b => Player.None,
        _ => Player.Two
    };
}
```

这段代码将 switch 开头的两个项目组合起来，允许模式同时使用这两个元素。

除了最后一个以外，都是位置模式。它为每个部分列出子模式。要使整体模式匹配，每个子模式都必须匹配其对应的部分。与属性模式一样，这些子模式可以是任何必要的其他模式。上面的前三行使用常量模式，第四行使用声明模式。

## 析构函数和位置模式

当你将两个或多个项目放在括号中时，位置模式可用。如果单个对象具有析构函数（第 34 级），它也适用于单个对象。析构函数将用于提取对象的部分，并尝试将这些部分与位置模式的相应元素匹配。

如果类型具有析构函数，你可以选择加上类型前缀、变量名后缀，或两者皆有：

```
Dragon (DragonType.Blue, LifePhase.Wyrmling) d => 100,
```

## var 模式

`var` 模式介于声明模式（如 `Choice a`）和丢弃模式之间。它不检查特定类型，但会给你一个新变量的访问权限。之前，我们这样做：

```
(Choice a, Choice b) when a == b => Player.None,
```

由于类型 `Choice` 已知，我们本可以使用 `var` 模式：

```
(var a, var b) when a == b => Player.None,
```

`var` 模式匹配任何类型，但它声明的变量在保护表达式和 `=>` 右侧的表达式中都可用。

## 带括号的模式

当你的模式开始变得复杂（尤其是使用许多 `and` 和 `or` 模式时），你可以将模式的部分放在括号中以进行分组并强制执行顺序。以下示例不太实用，但说明了这一点：

```
Snake { Length: (>2 and <5) or (>100 and <1000) } => 20,
```

## 与 switch 语句和 is 关键字一起使用的模式

switch 表达式是使用模式最常见的方式，但你也可以在 switch 语句和 `is` 关键字中使用它们。

## switch 语句

以下是使用 switch 语句而非 switch 表达式的 `DetermineWinner` 版本：

```
Player DetermineWinner(Choice player1Choice, Choice player2Choice)
{
    switch (player1Choice, player2Choice)
    {
        case (Choice.Rock, Choice.Scissors):
        case (Choice.Paper, Choice.Rock):
        case (Choice.Scissors, Choice.Paper):
            return Player.One;
        case (Choice a, Choice b) when a == b:
            return Player.None;
    default:
    }
    return Player.Two;
}
```

使用模式的 switch 表达式通常比其 switch 语句对应物更简洁。但有时，基于语句的特性是需要或可取的。

switch 语句允许你为单个分支堆叠多个模式，如上面所示的前三个模式。如果你在这样做时声明新变量（**var** 或声明模式），它们的名称有时会相互冲突。

## is 关键字

switch 允许你将项目归入几个基于规则的类别之一。**is** 关键字使你能够检查某物是否属于单个类别。以下是一个简单示例：

```
void TellUserAboutMonster(Monster monster)
{
    Console.WriteLine("There's a monster!");
    if (monster is Snake)
        Console.WriteLine("Why did it have to be snakes?");
}
```

我们不仅限于声明模式，尽管它通常与 **is** 一起使用。任何模式都可供我们使用。

**is** 关键字不能使用保护表达式，但我们可以始终使用 **&&** 来扩展它。

## 摘要

下表总结了 C# 中可用的不同模式：

| 模式名称 | 描述 | 示例 |
|---|---|---|
| 常量模式 | 匹配特定常量值 | 3 或 null |
| 丢弃模式 | 匹配任何内容（捕获所有） | – |
| var 模式 | 匹配任何内容并赋予新名称 | var x |
| 类型模式 | 如果对象在运行时是列出的类型，则匹配 | string |
| 声明模式 | 如果对象在运行时是列出的类型并为你提供新变量，则匹配 | string s |
| 属性模式 | 如果列出的属性与指定的子模式匹配，则匹配 | { LifePhase: LifePhase.Wyrmling } |
| 关系模式 | 如果对象大于、小于、大于等于或小于等于提供的值，则匹配 | >10, <= 1000 |
| 与模式 | 如果两个子模式都匹配，则匹配 | >1 and <10 |
| 或模式 | 如果任一（或两个）子模式匹配，则匹配 | <1 or >10 |
| 非模式 | 如果子模式不匹配，则匹配 | not null |
| 位置模式 | 如果元组/析构函数中的每个元素与其列出的子模式匹配，则匹配 | (Choice.Rock, Choice.Scissors) |

## 挑战：模式的药剂师 150 XP

帕特伦岛上居住着技艺高超的药剂师，他们需要一些帮助。药剂是通过一次添加一种原料，直到生产出有价值的药剂类型来调制的。如果你帮助他们按照以下规则制作药剂的程序，药剂师将把图案勋章给你：

- 所有药剂最初都是水。
- 向水中添加星尘会将其变成精华。
- 向精华中添加蛇毒会将其变成毒药。
- 向精华中添加龙息会将其变成飞行药水。
- 向精华中添加暗影玻璃会将其变成隐形药水。
- 向精华中添加闪耀宝石会将其变成夜视药水。
- 向夜视药水中添加暗影玻璃会将其变成浑浊药剂。
- 向隐形药水中添加闪耀宝石会将其变成浑浊药剂。
- 向浑浊药剂中添加星尘会将其变成幽灵药水。
- 其他任何情况都会导致废药。

## 目标：

- 为药剂和原料类型创建枚举。
- 告知用户当前拥有什么类型的药剂以及有哪些原料选项可用。
- 允许他们输入原料选项。使用模式将用户的响应转换为原料。
- 根据上述规则使用模式更改当前药剂类型。
- 允许他们在添加原料之前选择是完成药剂还是继续。如果用户决定完成药剂，则结束程序。
- 当用户制作出废药时，告知他们并从水开始重新开始。

