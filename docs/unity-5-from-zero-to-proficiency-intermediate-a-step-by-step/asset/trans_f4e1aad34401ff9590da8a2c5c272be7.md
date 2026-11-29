

## 创建武器

做得好：到这一阶段，我们可以发射射线并检测玩家前方的物体。因此，我们的下一步是创建并发射武器，并使用射线检测子弹是否击中目标以及击中位置。在此情况下，我们将在精确的撞击点实例化粒子。所以让我们打开脚本 **武器管理**。

首先，我们将定义一个占位符（即，一个可从 **检查器** 访问的 **公共** 变量），用于保存撞击点处要使用的粒子（即，射线与玩家前方物体之间的交点）。

- 请修改代码以声明一个新的 **游戏对象**，如下所示（新代码加粗）。

```csharp
public class ManageWeapons : MonoBehaviour
{
    Camera playersCamera;
    Ray rayFromPlayer;
    RaycastHit hit;
    public GameObject sparksAtImpact;
}
```

- 然后，我们将确保仅在按下特定键时才发射射线，方法是将以下代码添加到 **更新** 方法中（新代码高亮加粗）。

```csharp
Debug.DrawRay(rayFromPlayer.origin, rayFromPlayer.direction * 100, Color.red);
if (Input.GetKeyDown(KeyCode.F))
{
    if (Physics.Raycast(rayFromPlayer, out hit, 100))
    {
        print("The object " + hit.collider.gameObject.name + " is in front of the player");
        Vector3 positionOfImpact;
        positionOfImpact = hit.point;
        Instantiate(sparksAtImpact, positionOfImpact, Quaternion.identity);
    }
}
```

在前面的代码中，

- 我们检查 **F** 键是否已被按下（你也可以选择任何其他键），然后再进行射线检测。

- 然后我们创建一个名为 **撞击位置** 的新 **三维向量** 变量，用于存储撞击位置（即，这是射线与玩家前方物体之间的交点）。

- 我们使用撞击位置初始化此变量；该位置通过变量 hit.point 找到。

- 然后我们在此精确位置实例化一个新 **游戏对象**（即，sparksAtImpact）。

我们需要做的最后一件事是设置撞击时要发射的粒子变量（sparksAtImpact）。我们可以像以前一样，使用 **检查器** 来完成此操作。

- 请选择对象 FirstPersonCharacter（即，FPSController 对象内的对象）。

- 在 **检查器** 窗口中，在此对象名为 **武器管理** 的部分中，单击变量 SparksAtImpact 右侧的小圆圈，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_167_0.png)

图 4-4：撞击时添加新粒子效果（第 1 部分）

- 完成此操作后，将出现一个新窗口，您可以在其中执行搜索。

- 使用搜索字段搜索术语 smoke：这应该会返回包括名为 Smoke 的预制体在内的多个预制体。

![](img/1505e1cd164d9e83b2232566fbbd627b_167_1.png)

图 4-5：撞击时添加新粒子效果（第 2 部分）

- 双击名为 Smoke 的预制体以将其选中。

- 完成此操作后，**检查器** 应该现在为变量 SparksAtImpact 列出此预制体。

![](img/1505e1cd164d9e83b2232566fbbd627b_168_0.png)

完成此操作后，我们还可以做最后一件事来使射击更准确：添加准星。

- 将资源包中的准星图像导入到您的项目中。
- 创建一个新的 RawImage 对象（游戏对象 | UI | RawImage）。
- 使用 **检查器** 窗口，将其位置更改为 (0, 0, 0)，以便它显示在屏幕中心。

![](img/1505e1cd164d9e83b2232566fbbd627b_168_1.png)

最后，在 RawImage 部分中设置其纹理，方法是将准星纹理从您的 Project 窗口（即，您导入此纹理的位置）拖放到变量 Texture 中。

- 我们也可以使用 **层级** 或 **检查器** 窗口将此对象重命名为 crosshair。

- 完成此操作后，Game 视图应如下所示：

![](img/1505e1cd164d9e83b2232566fbbd627b_169_0.png)

图 4-9：显示准星

- 现在，我们可以运行场景，并使用准星瞄准不同的目标。

- 当您按下 F 键时，您应该会看到烟雾在撞击点处生成。

![](img/1505e1cd164d9e83b2232566fbbd627b_169_1.png)

图 4-10：射击目标。

最后但同样重要的是，我们将尝试管理这把特定枪支的弹药。您知道，目前，玩家可以无限射击；因此，我们可以给玩家一个初始子弹数量，并仅在还有子弹时才允许发射枪支。

- 请按如下方式修改脚本的开头（新代码加粗）。

```csharp
public class ManageWeapons : MonoBehaviour
{
    Camera playersCamera;
    Ray rayFromPlayer;
    RaycastHit hit;
    public GameObject sparksAtImpact;
    private int gunAmmo = 3;
}
```

在前面的代码中，我们声明了一个新变量，用于存储剩余弹药数量。

- 然后，我们可以按如下方式修改代码以管理这些弹药（新代码加粗）：

```csharp
if(Input.GetKeyDown(KeyCode.F) && gunAmmo > 0)
{
    if (Physics.Raycast(rayFromPlayer, out hit, 100))
    {
        print("The object " + hit.collider.gameObject.name + " is in front of the player");
        Vector3 positionOfImpact;
        positionOfImpact = hit.point;
        Instantiate(sparksAtImpact, positionOfImpact, Quaternion.identity);
    }
    gunAmmo--;
    print("You have " + gunAmmo + " bullets left");
}
```

在前面的代码中：

- 我们在开枪前检查是否有足够的弹药。
- 如果是，我们减少剩余子弹数量。
- 然后我们显示剩余子弹数量。

请运行场景，并检查射击三次后，您将无法再开枪。

## 管理伤害

到这一阶段，我们已经成功创建武器，并使用射线和准星精确发射子弹。话虽如此，能够管理目标（在本节中我们将其称为 NPC）将非常棒，即知道它们被击中了多少次以及何时应该被销毁（例如，被击中三次后）。为此，我们将创建一个脚本，用于存储 NPC 的生命值，计算其被击中的次数，每次被击中时降低其生命值，并在其生命值达到 0 后将其销毁。

那么，让我们创建我们的脚本。

- 请创建一个新的 C# 脚本并将其重命名为 **管理NPC**。

- 添加以下代码（新代码加粗）。

```csharp
public class ManageNPC : MonoBehaviour
{
    private int health;
    public GameObject smoke;
    void Start ()
    {
        health = 100;
    }
    public void gotHit()
    {
        health -= 50;
    }
}
```

在前面的代码中：

- 我们声明两个变量：**生命值** 和 **烟雾**；前者用于跟踪 NPC 的生命值，后者用于在 NPC 被销毁的时间和位置实例化粒子（例如，爆炸）。

- 然后我们在 **开始** 函数中将生命值初始化为 100。

我们还创建一个名为 **被击中** 的方法，该方法声明为 **公共**。这意味着它将可从此脚本外部访问。每当对象被击中时，将调用此方法；发生这种情况时，生命值将减少 **50**。

- 请将以下代码添加到脚本中（即，在类 **管理NPC** 内；新代码加粗）。

```csharp
public void Destroy()
{
    GameObject lastSmoke = (GameObject)(Instantiate(smoke, transform.position, Quaternion.identity));
    Destroy(lastSmoke, 3);
    Destroy(gameObject);
}
void Update()
{
    if (health <= 0) Destroy();
}
```

在前面的代码中：

- 在 **更新** 方法中，我们检查生命值的状态。如果生命值为 0 或更低，则调用 **销毁** 方法。
- 在 **销毁** 方法中，我们在 NPC 的位置实例化一个 **游戏对象**（例如，烟雾）。
- 然后我们在 3 秒后销毁烟雾，并同时销毁 NPC。

完成这些更改后，我们可以：

- 保存脚本。
- 将此脚本拖放到所有目标上。
- 使用 **检查器**，为嵌入在这些目标上的脚本设置变量 **烟雾**，方法是将您选择的预制体拖放到名为 **烟雾** 的变量上，用于链接到每个目标的脚本 **管理NPC**，粒子效果由您选择（例如，烟雾）。

完成此操作后，我们只需修改脚本 **武器管理**，以便在 NPC 被击中时可以修改每个 NPC 的生命值：

- 请打开脚本 **武器管理**。
- 按如下方式修改代码（新代码加粗）。

