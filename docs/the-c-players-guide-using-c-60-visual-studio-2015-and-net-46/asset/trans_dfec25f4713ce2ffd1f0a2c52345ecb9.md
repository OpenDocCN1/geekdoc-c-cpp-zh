

## 属性的动机

想象你正在创建一个简单的类来表示视频游戏中的玩家，目前长这样：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Properties
{
    class Player
    {
        private int score;
    }
}
```

假设你希望类外部能够获取和设置玩家分数的值。

“经典”的方法（我们上一章刚学过）是创建一个返回 **score** 值的方法和另一个设置 **score** 值的方法，可能还包含一些额外逻辑来检查分数是否有效（例如非负数）。这可以这样实现：

```
public int GetScore()
{
    return score;
}

public void SetScore(int score)
{
    this.score = score;
    if (this.score < 0)
        score = 0;
}
```

需要 getter 和 setter 方法的情况非常普遍。然而，使用这种方式有点麻烦。你总是需要写 **player.SetScore(10)**，这显得有些杂乱，可读性较差。

很诱人直接把 **score** 实例变量从 **private** 改成 **public**。那样你就可以简单地写 **player.score = 10**。这会非常方便，但有一个问题：现在实例变量是公开的，任何人都可以通过输入错误数据来搞乱它。这就是 **SetScore** 方法为我们处理的事情之一。

C# 有一个功能可以解决所有这些问题，它提供了一种干净的方式来获取或设置实例变量的值，而无需公开暴露它。这个功能称为 *属性*。

## 创建属性

属性只是一种创建 get 和 set 方法的简便方式，同时仍能保持高可读性。与上一示例中展示的两个方法不同，我们可以这样做：

```
public int Score
{
    get
    {
        return score;
    }
    set
    {
        score = value;
        if (score < 0)
            score = 0;
    }
}
```

这创建了一个 Score 属性。我们可以看到它是 public 的，所以任何人都可以使用它（当然，如果我们愿意，也可以使用 private）。我们还指定了属性的类型，在这里是 int。然后我们为它命名。

然后我们使用 get 和 set 关键字来显示当有人尝试读取属性值或设置属性值时应该发生什么。花括号内的代码几乎与 GetScore() 和 SetScore(int) 方法中的代码相同。

与普通方法（如 SetScore）不同，我们可以为方法列出参数。在属性中，我们不能列出参数。相反，我们会得到一个参数，可以使用关键字 value 来访问它。它接收调用者尝试设置的值。value 的类型与属性的类型相同。我们可以这样调用我们的属性：

```
Player player = new Player();
int currentScore = player.Score;
player.Score = 50;
```

当我们尝试从 Score 属性读取时，属性的 get 块内的代码会被执行并返回。当我们给 Score 属性赋值时，set 块内的代码会被执行。在这种情况下，值 50 会被放入 set 块内的 value 关键字中。

属性允许我们获取和设置实例变量的值，包括执行额外工作来验证用户尝试设置的内容，而不会使我们的代码更难以阅读。

值得一提的是，属性只是语法糖。在幕后，C# 编译器将这些转换回普通方法调用。但由于这一切都在幕后发生，我们并不真正关心这一点。我们只关心它让我们的代码更整洁。

只要有一个属性获取或设置特定实例变量的值，该实例变量就称为属性的 backing field。在上面的示例中，Score 属性使用 score 实例变量作为其 backing field。

属性不一定需要有 backing field。让我们看另一个示例，其中属性没有 backing field：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Properties
{
    class Time
    {
        private int seconds;

        public int Seconds
        {
            get
            {
                return seconds; // Seconds is the backing field here...
            }
            set
            {
                seconds = value;
            }
        }

        public int Minutes
        {
            get
            {
                return seconds / 60; // But there's no 'minutes' backing field here.
            }
        }
    }
}
```

你可以看到，这里有一个 **seconds** 实例变量，以及一个使用它作为 backing field 的 **Seconds** 属性。（顺便说一句，为实例变量使用小写名称，为匹配的属性使用大写名称是非常常见的。）

此外，我们还有一个 **Minutes** 属性，它根本没有 backing field。相反，我们只是做一些其他工作——在这里，返回秒数除以 60。

这个示例还向我们表明，属性不一定同时需要 **set** 和 **get** 块。你可以只有一个，或者两者都有。如果只有 **get** 块，那么该属性是 *只读* 的，因为你无法设置它。这正是我们刚才看到的 **Minutes** 属性的情况。如果只有 **set** 块，该属性将是 write-only 的。（尽管 write-only 属性很少真正有用。）

## 不同的可访问性级别

到目前为止，我们的属性都是 public 的。这意味着 getter 和 setter 对每个人都可访问。但是，可以使两者具有不同的可访问性级别。例如，我们可能希望 getter 是 public 的，这样每个人都可以读取它，而将 setter 设为 private，这样它只能从类内部更改。

要实现这一点，你可以在 **get** 或 **set** 关键字前指定访问修饰符，如下所示：

```
public int Score
{
    get // This is public by default, because the property is marked 'public'.
    {
        return score;
    }
    private set // This, however, is now private.
    {
        score = value;
    }
}
```

## 自动实现属性

你可能会发现自己在写很多像这样的东西：

```
private int score;

public int Score
{
    get
    {
        return score;
    }
    set
    {
        score = value;
    }
}
```

对于像这样的简单情况，C# 还能够创建自动实现属性，它们做的事情完全一样。与其写上面的任何代码（包括私有实例变量 score），你可以简单地说：

```
public int Score { get; set; }
```

这在幕后创建了一个 backing field，以及简单的 get 和 set 代码。在这种情况下，你无法访问 backing field。这是一种创建非常简单属性的简洁简写方式。

## 只读自动实现属性

你也可以创建只读自动实现属性。这些属性只能在构造函数中（或使用默认值，我们稍后会看到）写入。之后，它们的值就无法更改了：

```
public class Vector2
{
    public double X { get; }
    public double Y { get; }

    public Vector2(double x, double y)
    {
        X = x;
        Y = y;
    }
}
```

限制属性不可写入可能看起来有点奇怪。但是，在创建后使类型的所有数据都只读（使类型“不可变”）有某些优势。例如，你知道如果你有一个对象的共享副本，没有人会在你不知情的情况下更改其值，因为它们根本无法更改。不可变性是一个比只读属性更广泛的话题，我们将在本书后面再次讨论它。

