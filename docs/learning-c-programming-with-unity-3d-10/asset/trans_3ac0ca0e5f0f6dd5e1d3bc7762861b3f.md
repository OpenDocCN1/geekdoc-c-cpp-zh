

if (change < 10) {
    transform.position = new Vector3(0f, 0f, 0f);
}

我们可以使用两个 if 语句来完成相同的操作，就像使用 if-else 语句一样。这段代码将做同样的事情，但这会让程序员抓狂。如果你写错其中一个 if 语句，代码还会导致更多错误和奇怪的行为。

### 4.11.5.2 否则如果

到目前为止，我们已经观察了 if 和 else。为了允许超过两种状态，我们可以使用 else if 来进一步向逻辑中添加条件。

```
void Update ()
{
    if (change > 10) {
        transform.position = new Vector3(3f, 0f, 0f);
    } else if (change < -10) {
        transform.position = new Vector3(-3f, 0f, 0f);
    }
}
```

我们可以将代码留在此处供你测试。将 change 值在大于 10 和小于 -10 的数字之间来回滑动。这种循环会让立方体在两个位置之间跳跃。如果我们希望当 change 值介于 -10 和 10 之间时有一个默认情况，接下来我们需要一个第三个条件，用于当 if 和 else 都不为真时。

```
void Update ()
{
    if (change > 10) {
        transform.position = new Vector3(3f, 0f, 0f);
    } else if (change < -10) {
        transform.position = new Vector3(-3f, 0f, 0f);
    } else {
        transform.position = new Vector3(0f, 0f, 0f);
    }
}
```

添加最终 else 后，我们可以捕获 if 和 else if 都不为真的情况。现在，当调整 change 的值时，立方体有三个可跳转的位置。如果这个逻辑看起来晦涩，不妨用普通英语大声思考步骤，这是一个很好的练习。如果 change 大于或等于 10，则将立方体移动到 3, 0, 0。否则如果 change 小于或等于 -10，则将位置设置为 -3, 0, 0。否则将位置设置为 0, 0, 0。if 语句必须以 if 开头。最后一条语句必须以 else if 或 else 结尾。在 else if 之前的语句会导致错误。最终 else 必须放在一长串 else if 语句的末尾。每条语句中可以包含的内容没有限制，尽管在每条语句中使用不同参数时，逻辑可能会失去一些合理性。

## 4.11.6 重新排列逻辑

一旦我们开始将大量变量与逻辑结合使用，可能就会开始使用更多变量。此时，回顾一下作用域变得很重要，这样我们就能记住变量存在的时间和位置。

从网站 https://github.com/badkangaroo/UnityProjects/archive/master.zip 下载项目并打开 LogicScene。在 Project 面板中打开已附加到游戏层级中某个立方体的 Logic.cs。MonoDevelop 应该会启动。已创建一些公共变量，并且在场景中应该已经分配了 A_Cube、B_Cube 和 C_Cube。如果没有，则可以轻松地在 Unity 编辑器的属性编辑器面板中将对象拖放到它们的插槽中。

现在，让我们专注于 Update () 循环，为我们的小立方体朋友添加一些行为。在 Google 上快速搜索 "Unity change material color" 会发现 renderer.material.color = Color.red。为了查看此函数是否有效，我们将其添加到第一个 Update () 中；

```
void Update () {
    renderer.material.color = Color.red;
}
```

果然，游戏启动时我们的立方体会变成红色。好吧，我们知道这个函数能完成我们需要的功能。

```
void Update () {
    Color col = Color.red;
    renderer.material.color = col;
}
```

为了在游戏运行时实现可见的颜色变化，我们需要将颜色赋值改为变量。但是，在本示例中，我们在声明时动态设置了一次。在游戏中再次检查可确认这同样有效。

```
public GameObject A_Cube;
public GameObject B_Cube;

void Update () {
    Color col = Color.red;
    float Ax = A_Cube.transform.position.x;
    float Ay = A_Cube.transform.position.y;
    float Bx = B_Cube.transform.position.x;
    float By = B_Cube.transform.position.y;
    renderer.material.color = col;
}
```

接下来，我们想要从世界中放置的其他立方体收集一些场景数据。我们已将 A_Cube 和 B_Cube 添加到类中。要分配这些对象，请在场景中创建几个额外的立方体，并将它们从层级面板拖到 Inspector 面板的插槽中。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_162_0.png)

我们现在拥有 A_Cube 和 B_Cube 的 x 和 y 坐标。现在，为了创建一个简单的放置谜题，我们可以使用一些逻辑来操纵立方体的颜色。我们将检查 A 的 x 坐标与 B 的 x 坐标。当 Ax 大于 Bx 时，我们将把立方体的颜色从黑色改为蓝色。

```
public GameObject A_Cube;
public GameObject B_Cube;
void Update ()
{
    Color col = Color.red;
    float Ax = A_Cube.transform.position.x;
    float Ay = A_Cube.transform.position.y;
    float Bx = B_Cube.transform.position.x;
    float By = B_Cube.transform.position.y;
    if (Ax > Bx) {
        col = Color.black;
    } else if (Ax < Bx) {
        col = Color.blue;
    }
    renderer.material.color = col;
}
```

要查看此代码的实际效果，请转到 Scene 面板，选择 A 或 B 立方体之一，沿着 x 轴或红色箭头移动它。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_163_0.png)

现在，在 x 轴上移动 A_Cube 或 B_Cube 之一会将立方体的颜色从蓝色切换为黑色。if 语句的位置很重要。if 语句在代码中出现的顺序会直接影响我们设置的材质的最终颜色。关注第一个 if 语句。

```
if (Ax > Bx) {
    float d = Ax + Bx;
    if (d > 5.0f) {
        col = Color.yellow;
    }
    col = Color.black;
} else if (Ax < Bx) {
    col = Color.blue;
}
```

在下面的代码的第一条语句中，我们在 if (d > 5.0f) 语句之前设置了 col = Color.black。如果 Ax 和 Bx 之间的距离大于 5，我们将颜色设置为黄色。但是，在本示例中，什么也不会发生。

```
if (Ax > Bx) {
    col = Color.black;
    float d = Ax + Bx;
    if (d > 5.0f) {
        col = Color.yellow;
    }
} else if (Ax == Bx) {
    col = Color.blue;
}
```

要获得任何效果，我们需要更改设置颜色的代码位置。将第二个 if 语句放在第一个 if 语句内部，可确保在退出第一个 if 语句之前颜色保持为黄色。当第二条语句运行时，col 会被设置为 Color.yellow。语句结束后，它会退出一层，然后 col 被设置为 Color.black，并跳过其余 if 语句，如果第一个 if 语句为真，则将颜色设置为黑色。起初，这对某些人来说可能显而易见，但亲眼看到这一点很重要。

### 4.11.6.1 有缺陷的逻辑

```
if (d > 5.0f) {
    col = Color.yellow;
    if (d > 3.0f) {
        col = Color.cyan;
    }
}
```

为了更好地理解这段代码，我们可以查看流程图：

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_164_0.png)

如果我们查看第二个 if 语句，会发现可以添加更多逻辑。在 d > 5.0f 语句内部添加另一个 if 语句，以在 d 大于 3.0f 时将颜色改为青色，这始终会被证明为真。这意味着立方体永远不会变成黄色。要允许同时出现黄色和青色，我们需要想出一种不同的方法来决定每种颜色出现的时机。

```csharp
if (d > 5.0f) {
    col = Color.yellow;
    if (d > 10.0f) {
        col = Color.cyan;
    }
}
```

修改代码使一个 if 语句紧随另一个之后，我们可以在 d 大于 10.0f 时将颜色设置为青色。但是，没有必要这样编写代码。

```csharp
if (d > 5.0f) {
    col = Color.yellow;
}
if (d > 10.0f) {
    col = Color.cyan;
}
```

这段代码是同一段代码的另一个版本，其中一个 if 语句不位于另一个 if 语句内部。使用多个 if 语句时，如果 if 语句不互相嵌套，逻辑更容易遵循。在弄清楚如何添加另一个逻辑步骤时，有一些需要避免的额外概念。

### 4.11.6.2 不可达代码

```csharp
if (d > 5.0f) {
    col = Color.yellow;
    if (d < 3.0f) {
        col = Color.green;
    }
}
```

当我们在另一个距离检查内部添加一个检查距离 d 的 if 语句时，很容易创建永远不会被执行的代码。如果在检查 d 是否大于 5.0f 时，d 的值永远不会小于 3.0f，那么检查 d 是否小于某个值的代码永远不会被看到。此类语句被视为不可达，因为编译器无法捕获它们。这取决于你梳理逻辑的能力，以判断代码语句何时不可达。

```csharp
if (Ax > Bx) {
    col = Color.black;
    float d = Ax + Bx;
    if (d < 3.0f) {
        col = Color.green;
    }
    if (d > 5.0f) {
        col = Color.yellow;
    }
    if (d > 10.0f) {
        col = Color.cyan;
    }
} else if (Ax < Bx) {
    col = Color.blue;
}
```

