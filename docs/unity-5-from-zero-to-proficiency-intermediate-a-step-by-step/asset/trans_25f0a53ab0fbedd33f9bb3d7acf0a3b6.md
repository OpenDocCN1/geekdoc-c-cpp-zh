

![](img/1505e1cd164d9e83b2232566fbbd627b_254_0.png)

图 5-48: 调整枪支的变换属性

- 在 Hierarchy 窗口中，将此对象重命名为 hand_gun。

![](img/1505e1cd164d9e83b2232566fbbd627b_254_1.png)

图 5-49: 向 NPC 添加枪支

完成此操作后，您应该在场景视图中看到枪出现在 NPC 前面。您可以通过以下步骤检查 NPC 射击时枪是否位于正确位置：

- 选择对象 NPC1。
- 将焦点放在此对象上 (SHIFT + 5)。
- 播放场景。
- 打开 Animator 窗口（您可以先按 CTRL + 1 切换到场景视图，然后使用鼠标选择 Animator 窗口）。

- 将变量 lowHealth 和 withinArmsReach 设置为 false，然后设置变量 gotHit。
- 在场景视图中观察对象 NPC1；它应该如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_255_0.png)

图 5-50: 定位枪支

接下来，我们需要仅在 NPC 射击时启用此对象：

- 打开脚本 ControlNPCFSM。
- 在类开头添加以下代码。

```
private GameObject gun;
```

- 然后在方法 Start 中添加以下代码。

```
gun = GameObject.Find("hand_gun");
gun.active = false;
```

最后，向 Update 方法添加以下代码（新代码为粗体）。

```
else if (info.IsName("SHOOT"))
{
    GetComponent<NavMeshAgent>().Stop();
    if(anim.IsInTransition(0)&&
    anim.GetNextAnimatorStateInfo(0).IsName("FOLLOW_PLAYER")) gun.active = false;
    else gun.active = true;
    transform.LookAt(GameObject.Find("playerMiddle").transform);
    if (info.normalizedTime >= 0.98)
    {
        GameObject.Find("FPSController").GetComponent<ManagePlayerHealth>().decreaseHealth(5);
    }
}
```

在之前高亮显示的粗体代码中：

- 我们检查 **动画控制器** 是否正在过渡，以及它是否正在从状态 **射击** 过渡到名为 **跟随玩家** 的状态。
- 验证此操作后，我们只需禁用枪支，使其不可见。
- 方法 **获取下一个动画器状态信息()** 提供第一层中将要达到的下一个状态（因此参数为 0）。然后我们使用方法 **按名称** 来获取其名称。

我们最后需要做的是：

- 显示玩家的生命值和生命数量。
- 当生命值较低时重新加载关卡。
- 当玩家收集弹药时增加生命值。
- 将生命数量减一。

因此我们将相应地修改脚本 **管理玩家健康**。

- 打开脚本 **管理玩家健康**。
- 在类开头添加此代码（即声明其他变量的位置）。

```
int nbLives = 3;
```

- 按以下方式修改方法 **减少健康**。

```
public void decreaseHealth(int healthIncrement)
{
    print ("Decreasing health by " + healthIncrement);
    health -= healthIncrement;
    if (health <= 0) restartlevel();
}
```

然后向脚本添加以下方法（在类末尾）：

```
public void increaseHealth(int healthIncrement)
{
    health += healthIncrement;
}
public void restartlevel()
{
    nbLives--;
    health = 100;
    Application.LoadLevel(Application.loadedLevel);
}
public void Awake()
{
    DontDestroyOnLoad(transform.gameObject);
}
```

在之前的代码中：

- 我们创建一个增加玩家生命值的方法。
- 我们创建一个在玩家失去一条生命后重新启动当前关卡的方法。
- 我们创建一个方法，以确保与此脚本关联的对象（即玩家）是持久的。换句话说，即使重新加载场景，此对象也不会被销毁。这意味着每当重新加载场景时，生命值和生命数量的信息也会被保留。

最后，在 Start 函数中添加以下代码（新代码为粗体）：

```
void Start ()
{
    GameObject [] clones = new GameObject [2];
    clones = GameObject.FindGameObjectsWithTag("Player");
    if(clones.Length > 1) Destroy (clones[1]) ;
}
```

在之前的代码中：

- 由于我们将重新启动，关卡中将已经包含一个名为 FPSController 的对象。
- 结果将会有两个这样的对象（即，之前的对象将使用方法 DontDestroyOnLoad 保留）。
- 因此我们检测是否有重复项并删除其中一个。
- 最后我们将生命值设置为 100。

完成此操作后，我们只需创建并添加生命值包：

- 请复制预制体 ammo_gun。
- 将复制的预制体重命名为 health_pack。
- 创建标签 health_pack 并将其应用于此预制体。
- 将此预制体拖放到场景中。
- 这应该会创建一个名为 health_pack 的新对象及其内部名为 ammo_label 的对象，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_258_0.png)

图 5-51: 识别生命值包的标签

- 单击 ammo_label 对象。
- 使用 Inspector 窗口，将其文本更改为生命值包。

![](img/1505e1cd164d9e83b2232566fbbd627b_258_1.png)

图 5-52: 更改生命值包的标签

- 然后，为了使这些更改应用于预制体，您可以选择此对象，并使用 Inspector 窗口单击屏幕右上角的“应用”按钮，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_259_0.png)

图 5-53: 将更改应用到预制体

我们现在将修改脚本，以便在与生命值包碰撞时增加生命值：

- 请打开脚本 ManageWeapons2.cs。
- 在方法 manageCollisions 的末尾添加以下代码。

```
if (tagOfTheOtherObject == "health_pack")
{
	GameObject.Find("FPSController").GetComponent<ManagePlayerHealth>().increaseHealth(50);
	Destroy (hit.collider.gameObject);
}
```

- 按以下方式修改脚本 ManagePlayerHealth 中的方法 increaseHealth（新代码为粗体）。

```
public void increaseHealth(int healthIncrement)
{
	health += healthIncrement;
	if (health > 100) health = 100;
}
```

- 您也可以通过在同一脚本（即 ManagePlayerHealth）的 Update 方法中添加以下代码来检查生命值。

```
print ("Health is: " + health);
```

- 请测试您的场景，并检查在被子弹击中并收集生命值包后，您的生命值是否增加（即，您可以查看控制台窗口）。

> 在测试游戏之前，请确保在 Animator 窗口中将变量 gotHit 设置为 false。

最后但同样重要的是，我们将在屏幕上显示生命值和生命信息：

- 通过复制对象 userInfo 两次来创建两个新的 UI 文本对象。
- 将副本重命名为 healthInfo 和 livesInfo。

- 将它们放置在 userInfo GameObject 正上方（您可以暂时切换到 2D 视图来查看并相应移动这些对象，选择其中一个，并通过按 CTRL + F 将其聚焦）。

> 在场景视图处于活动状态时，您可以直接按键盘上的 2 键在 2D/3D 模式之间切换。

![](img/1505e1cd164d9e83b2232566fbbd627b_260_0.png)

图 5-54: 调整 UI 文本对象的位置

然后，我们只需修改脚本 ManagePlayerHealth。

- 请打开脚本 ManagePlayerHealth。
- 在脚本开头添加以下代码。

```
using UnityEngine.UI;
```

- 按以下方式修改方法 Update：

```
void Update ()
{
    print ("Health" + health);
    GameObject.Find ("healthInfo").GetComponent<Text>().text = "Health: " + health;
    GameObject.Find ("livesInfo").GetComponent<Text>().text = "Lives: " + nbLives;
}
```

> 通常最好不要在 Update 方法中使用 GameObject.Find 或任何耗时语句。因此，您可以（但这只是可选的）通过创建指向对象 livesInfo 的全局变量来修改此代码。然后，您可以在 Start 函数中使用方法 GameObject.Find 初始化此对象；最后，您可以在 Update 函数中使用此对象（而无需使用方法 GameObject.Find）。

- 您现在可以运行场景并检查屏幕上是否显示生命数量和生命值。

