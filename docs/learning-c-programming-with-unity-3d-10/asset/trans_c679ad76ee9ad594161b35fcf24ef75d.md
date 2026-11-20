
本示例位于本书 Unity 3D 项目资源的 Architecture 目录中。虽然本章不一定需要编写太多代码，但它是一个不错的参考；如果你觉得需要跟随实际文件操作，可以查看。

## 8.12.1 规划结构

即使是最小的项目也可能是一项巨大的工程。在编程方面，几乎不存在“过度组织”这一说。当编程组织良好时，阅读和编写也会变得容易得多。你的具体任务会变得精确，有时也更简单。

你的游戏根目录或基础目录应该命名为比较通用的名称，但要是你能记住的名称。最常见的是你的团队或公司名称，例如 AwesomeGameCo 或 AwesomeGameSystem。这作为项目中最通用函数和类的容器。我们稍后会回来讨论哪些类应该位于此命名空间中。

如果你打算只制作一款游戏，那么特定于游戏的命名空间可能不是必须的，但我相信你的愿景比这更宏大。在广泛的命名空间之后，应该考虑为你的游戏创建一个稍微具体的命名空间。因此，我们可能会看到 AwesomeGameCo.ZombieGame，它将包含特别适用于僵尸游戏的类。

ZombieGame 应该由更多特定于僵尸游戏的类和函数组成，但不用于实现实际的僵尸。ZombieGame 命名空间应该实现诸如启动游戏、创建场景以及观察和结束游戏等功能。在 ZombieGame 命名空间内，你可以实现更具体的命名空间，用于场景管理、玩家管理、输入管理器等等。

不同类别旨在将你的类分门别类，以防止任务重叠。如果僵尸动画中的某个东西正在与网络通信以更新分数，那么你就有可能出现问题。

命名空间的目的是为游戏中的不同任务创建组织结构，例如，为玩家、环境、效果、怪物和武器分别创建命名空间。每个主要类别都应该有自己的命名空间。

## 8.12.2 修复命名空间

你可能已经注意到，MonoBehaviour 使用了一种在美式英语中不常见的拼写。如果这让你困扰，可以轻松修复，只需为你自己的游戏公司创建一个起始命名空间即可。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_664_0.png)

在这里，我们可以将 MonoBehaviour 简单地重命名为 Behavior。

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo
{
    public class Behavior : MonoBehaviour
    {
    }
}
```

这意味着，如果拼写让你困扰，你可以为自己的类继承自 Behavior 而不是 MonoBehaviour。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_665_0.png)

在 GameCo 目录下的 ZGame 目录中，只要添加 using AGameCo; 指令，你就可以将以下 GameInit 类的基类设置为 Behavior 而不是 MonoBehaviour。

```csharp
using UnityEngine;
using System.Collections;
using AGameCo;
public class GameInit : Behavior {
    //Use this for initialization
    void Start () {

    }
    //Update is called once per frame
    void Update () {

    }
}
```

它的工作方式与 MonoBehaviour 相同；不过，它更短，且拼写中没有多余的 u。因此，我们可以使用命名空间来为其他类进行泛化，以造福于我们。AGameCo 命名空间也可以用于存储游戏的一般信息。GameInfo.cs 类可以包含以下内容：

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo
{
    public class GameInfo
    {
        private static int timesPlayed;
        public static int TimesPlayed
        {
            get
            {
                return timesPlayed;
            }
            set
            {
                timesPlayed = value;
            }
        }
    }
}
```

当然，这段代码可以大幅扩展以包含更多信息，但作为一个一般性的想法，这是一个值得遵循的有趣概念。如果你计划收集用户数据，那么在 AGameCo 命名空间的根目录下放置一个 GameInfo 类是一个不错的起点。

那么，为什么是 AGameCo 而不是 AwesomeGameCompany？较短的名称要容易输入得多。还有个简单的事实是，字母越多，需要的空间就越大。保持所有命名简短有助于防止出现庞大的命名空间。

当然，某些命名约定和编码标准规定使用全称。是否使用长名称取决于你自己的项目决定。在某些情况下，长名称更有意义。就清晰度和描述性而言，长名称可以确保你知道自己引用的是什么对象。较短的名称可能会掩盖类或命名空间的真正用途。无论哪种情况，如果是你自己的项目，随心所欲即可。如果你是在已有代码的基础上工作，那么顺其自然，尽量不要打破现状。

AGameCo 命名空间也是存储任意数量结构体的好地方。在 GameStats.cs 中，你可以有一个如下所示的简短结构体：

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo {
    public struct GameStats
    {
        public int timesPlayed;
        public int timesDied;
        public int zombiesKilled;
        public float hoursPlayed;
    }
}
```

就这样，通过限制每个类的作用域，你限制了需要查找 GameStats 结构体创建位置的地方数量。它在 GameStats.cs 中；无需查看其他地方。这意味着之前的 GameInfo.cs 可以使用 GameStats 结构体。

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo
{
    public class GameInfo
    {
        private int timesPlayed;

        public int TimesPlayed
        {
            get
            {
                return timesPlayed;
            }
            set
            {
                timesPlayed = value;
            }
        }
        public GameStats GetGameInfo()
        {
            GameStats gameStats = new GameStats();
            gameStats.timesPlayed = timesPlayed;
            return gameStats;
        }
    }
}
```

现在我们可以在 GameInfo 类中编写 GetGameInfo() 函数。因此，命名空间可以在一个井井有条的系统中将结构体与类耦合。当每个文件中一次只需要关心一个对象时，命名类和文件会更容易。另外请注意，如果你使用的是 AGameCo 命名空间，则不需要添加 using AGameCo; 指令。添加命名空间既使用该命名空间，又扩展其内容。

当你只查看几十行代码时，这也使得错误更容易被发现。如果结构体 GameStats 位于 GameStats.cs 中且只有几行代码，怎么会出错呢？调试只有几行代码需要检查的文件也容易得多。

使用版本控制系统时，你可以查看谁最后修改了 GameStats.cs 文件以及他或她做了哪些更改。因此，如果该文件中出了问题，你知道该找谁询问更改的原因。

注意：某些版本控制系统具有内置的 blame 功能。如果你在一个大型团队中工作，这可能是一个首选系统，用来告诉人们他们有东西需要修复。如果他们花太长时间才去修复自己的 bug，那么你可以朝他们发射一支 Nerf 飞镖作为激励。

## 8.12.3 命名空间和目录结构

类的目录增加了项目的结构。保持目录名称与类和命名空间的名称匹配是一种良好的做法。例如，如果你开始向 ZGame 添加一些不同的类，例如在 DamageType.cs 中用于选择被子弹、刀或其他武器击中时不同效果的枚举：

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame
{
    public enum DamageType : byte
    {
        bullet,
        knife,
        axe,
        rocket,
        fire,
```
