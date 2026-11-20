

switch 和 goto 语句共享用于标签的 : 冒号表示法。但是，goto 允许你在代码块中的任何位置设置标签，而 switch 语句仅允许在 switch 语句内部使用标签。当使用 goto 时，它会将软件发送到被告知跳转的标签后面的行。

## 6.16.2 僵尸状态机

让我们先在 Unity 3D 中构建一个简单的僵尸角色。我使用 GameObject → Create Other → Capsule 菜单创建了一个僵尸角色。为此，我需要通过选择 Component → Physics → Rigidbody 添加一个 Rigidbody 组件，然后将参数更改为以下设置：

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_400_0.png)

通过添加一些 Drag，我们可以防止 Rigidbody 在表面上像在冰上一样滑动。由于不需要 Gravity，我们也将其关闭。为了防止僵尸倾倒，我们需要冻结 X 和 Z 旋转。他仍然需要环顾四周，因此我们将保持 Y 未冻结。然后为了让他保持在地面上，我们将冻结 Y 位置。

为了好玩，我添加了小球体作为眼睛，但确保移除了附加到僵尸胶囊对象的球体对象上的碰撞组件。你也可以使用 Project 菜单中的 Create → Material 创建一个 Material。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_400_1.png)

这样可以让你把小家伙变成绿色。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_401_0.png)

创建 Material 并设置其颜色后，你只需将其拖放到场景编辑器中 Capsule 的 Mesh 上即可。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_401_1.png)

将 ZombieState.cs 添加到对象后，将对象从 Hierarchy 面板拖动到 Project 面板。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_402_0.png)

这创建了一个 Unity 3D 预制体对象。预制体是一个精美打包的对象，是不同对象的集合。如果我们需要对场景中该家伙的多个实例进行更改，这可以节省一些时间。我们只需对其中一个进行修改，然后可以在 Inspector 面板中按下“应用更改到预制体”按钮，更改将传播到来自同一预制体的其他所有对象。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_402_1.png)

这将更新场景中预制体的所有副本。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_403_0.png)

创建 ZombiePrefab 的多个副本。使用 GameObject → Create Other → Plane 菜单添加一个 Plane，以便僵尸有地方行走。然后将其大小设置为以下设置：

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_403_1.png)

此外，我使用 GameObject → Create Other → Directional Light 菜单创建了一个 Directional light，以确保没有任何东西显示为黑色。这将让我们从 Main Camera 中看到一些东西。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_404_0.png)

我的场景中有一些额外的内容，我们稍后会涉及。如果僵尸看起来不符合最新的视频游戏图形标准，你说得对。这通常被称为“程序员艺术”。如果你是艺术家，那么你可能想花些时间在这里把事情弄得更漂亮一些。不过，我会让你自己去做。

标签传统上被视为混乱。但是，在某些情况下，它们可以用得很好，例如简单的人工智能（AI）行为。僵尸 AI 可以存在于有限数量的状态中；在许多情况下，状态通常存储在 enum 中；我们将以 enum 中的仅两个值开始。创建 ZombieState.cs 是我们的起点。在新的 C# 文件中，我们将添加一个带有以下信息的简单 enum，然后创建一个变量来保存该 enum，如下所示：

```
enum ZState{
    idling,
    wandering,
}
ZState MyState;
```

然后为了存储一些额外信息，我们需要一个计时器来检查在每个状态中停留多久。为了实现一些基本的有趣行为，我们需要一个变量来存储离僵尸最近的对象和最远的对象。这被认为是相当标准的做法，因为任何特定的怪物在同一时间只能处于一种状态。代码随后变成一个大的 switch 语句，每个状态特定的代码嵌入在 switch 语句的每个段中。但是，我们可以使用 switch 语句来简单控制要跳转到哪个 goto 标签。

```
float stateTimer;
float closestDistance;
float furthestDistance;
GameObject closestGameObject;
GameObject furthestGameObject;
```

有了这些值，我们就能构建一些有趣的僵尸游荡和闲置行为。在 Start() 函数中，我们需要初始化这些值以便以后使用。

```csharp
void Start()
{
    stateTimer = 0.1f;
    MyState = ZState.idling;
    closestDistance = Mathf.Infinity;
}
```

僵尸现在有一个短计时器来开始，然后我们会有一个初始状态。由于 closestDistance 变量初始值为 0，我们需要将其设为一个大数，否则没有任何东西会比默认值更近，这需要用 Mathf.Infinity 来修正，这确实是一个相当大的数字。然后我们在 Update() 函数开头添加一个 switch 语句，以跳转到 Update() 函数内部的不同 goto 标签。

```csharp
void Update()
{
    switch (MyState)
    {
        case ZState.idling:
            goto Idling;
        case ZState.wandering:
            goto Wandering;
        default:
            break;
    }
    Idling:
        return;
    Wandering:
        return;
}
```

这为构建更多有趣的行为提供了基本的起点。如果我们查看 Idling，应该添加一个系统，在继续之前在循环中停留片刻。

```csharp
Idling:
    stateTimer -= Time.deltaTime;
    if(stateTimer < 0.0f)
    {
        MyState = ZState.wandering;
        stateTimer = 3.0f;
    }
    return;
```

如果我们从 stateTimer -= Time.deltaTime; 开始，我们将按每帧之间经过的时间递减 stateTimer。一旦它小于 0.0f，我们将把 MyState 值设置为另一个状态，并向 stateTimer 添加时间。

```csharp
Wandering:
    stateTimer -= Time.deltaTime;
    if(stateTimer < 0.0f)
    {
        MyState = ZState.idling;
        stateTimer = 3.0f;
    }
    return;
```

现在我们有一个系统，大约每 3.0f 秒在各个状态之间切换。标签后面的 return; 告诉 Update() 函数在 return 处停止评估代码，并从顶部重新开始。为了添加闲置行为，我们将创建一个名为 LookAround() 的新函数。

```csharp
void LookAround()
{
    GameObject[] Zombies = (GameObject[])
    GameObject.FindObjectsOfType(typeof(GameObject));
    foreach (GameObject go in Zombies)
    {
        ZombieState z = go.GetComponent<ZombieState>();
        if(z == null || z == this)
        {
            continue;
        }
        Vector3 v = go.transform.position - transform.position;
        float distanceToGo = v.magnitude;
        if (distanceToGo < closestDistance)
        {
            closestDistance = distanceToGo;
            closestGameObject = go;
        }
        if (distanceToGo > furthestDistance)
        {
            furthestDistance = distanceToGo;
            furthestGameObject = go;
        }
    }
}
```

这个函数中有几个事情在发生。首先，我们有顶部的这一行：

```
GameObject[] Zombies = (GameObject[])
GameObject.FindObjectsOfType(typeof(GameObject));
```

这行代码会遍历场景中的所有 GameObjects，并准备一个名为 Zombies 的数组，其中包含场景中的每个游戏对象。既然我们有了一个数组，就可以遍历每个对象来查找另一个僵尸。为此，我们从一个 foreach 循环开始。

```
foreach (GameObject go in Zombies)
{
    ZombieState z = go.GetComponent<ZombieState>();
}
```

然后我们使用 ZombieState z = go.GetComponent<ZombieState>(); 来检查 GameObject go 是否附加了 ZombieState 组件。这确保我们不会遍历诸如地面平面、灯光或主摄像机之类的东西。为了进行此检查，我们使用以下行：

```
if (z == null || z == this)
{
    continue;
}
```

## 6.16.3 this 作为对自身的引用

这里我们还看到了 z == this，这一点很重要指出。返回的数组包括场景中所有附加了 ZombieState 组件的对象。这包括正在进行检查的 ZombieState。

