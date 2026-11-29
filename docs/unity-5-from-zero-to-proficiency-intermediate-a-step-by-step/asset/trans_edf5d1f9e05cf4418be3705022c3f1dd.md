

完成此操作后，我们只需向这些盒子添加一个 3D 文本，以便在游戏过程中轻松识别它们。

- 请创建一个新的 3D 文本对象（游戏对象 | 3D 对象 | 3D 文本）。
- 将此对象重命名为 ammo_label。
- 将此对象拖放到对象 ammo_gun 上，使其成为该对象的子对象。

![](img/1505e1cd164d9e83b2232566fbbd627b_190_0.png)

图 4-13: 将 3D 文本设置为 ammo 对象的子对象

然后，选择此对象（ammo_label），并在检查器窗口中按如下方式更改其属性：

- 位置: (0, .8, 0).
- 缩放: (0.15, 0.15, 0.15).
- 在名为 Text Mesh 的部分中，将 Text 属性更改为 Gun Ammos。
- 在名为 Text Mesh 的部分中，将 Anchor 属性更改为 Middle-centre。
- 在名为 Text Mesh 的部分中，将 Alignment 属性更改为 Centre。
- 完成这些修改后，效果应如下所示：

![](img/1505e1cd164d9e83b2232566fbbd627b_191_0.png)

图 4-14: 向对象添加 3D 文本

- 然后，您可以重复上述步骤，为对象 ammo_auto 创建一个新的 3D 文本标签，显示文本“Auto Gun Ammos”。例如，您可以复制之前的标签，将副本添加到对象 ammo_auto，并更改其位置。

![](img/1505e1cd164d9e83b2232566fbbd627b_191_1.png)

图 4-15: 带有 3D 标签的两个弹药包

我们在此处可以添加的最后一个有趣细节是，从这些包中创建预制体，以便以后可以实例化或修改它们。

- 将名为 ammo_gun 的对象拖放到项目窗口。
- 这将创建一个名为 ammo_gun 的预制体。
- 对对象 ammo_auto 重复这些步骤。

![](img/1505e1cd164d9e83b2232566fbbd627b_192_0.png)

现在我们可以：

- 停用场景中存在的两个弹药。
- 将我们创建的每种弹药预制体（或更多）拖放到场景中。您可能需要调整它们的位置，使其位于地面之上，例如 y=1.2。
- 播放场景以测试是否仍可收集这些弹药。

> 通过为这些弹药包创建预制体，我们创建了可重用（或实例化）的模板，可以从场景视图（即，通过将这些预制体拖放到场景中）或从代码（在游戏运行时实例化这些预制体）中使用。例如，当您希望平衡游戏难度并在玩家遇到麻烦并需要弹药时生成一些弹药，这很有用。

## 创建榴弹发射器

此时，我们的武器管理系统运行良好；但是，我们只需添加投掷手榴弹（以及拾取相应弹药）的功能。为此，我们将使用刚体物理（如上一章中所用）来推进手榴弹，并在适用时造成伤害。为此，我们将：

- 创建一个附加到玩家的发射器。
- 当按下 **F** 键且选择了榴弹发射器时，我们将在玩家观察的方向推进一个手榴弹，前提是我们有足够的弹药。
- 手榴弹将在几秒钟后爆炸。
- 爆炸时，手榴弹特定半径内的所有对象都将被销毁。

那么，让我们开始吧。

- 创建一个新的空对象（**游戏对象 | 空对象**）并将其重命名为 **launcher**。
- 将此对象拖放到对象 **FirstPersonCharacter** 上方（而不是 **FPSCController**），使发射器成为对象 **FirstPersonCharacter** 的子对象。
- 将其位置修改为 **(0, 0, 0)**。
- 创建一个新的 **Sphere** 对象（**游戏对象 | 3D 对象 | 球体**）。
- 将此对象重命名为 **grenade**。
- 将其缩放属性修改为 **(0.2, 0.3, 0.2)**。
- 如果需要，也可以为其添加颜色。
- 通过选择 **组件 | 物理 | Rigidbody** 向此对象（即手榴弹）添加 **Rigidbody** 组件。

完成此操作后，我们可以开始修改脚本 **ManageWeapons**，以便能够推进此手榴弹：

- 打开脚本 **ManageWeapons**。
- 在类的开头添加以下代码，以声明一个将从 **检查器** 访问的占位符，用于设置要发射的手榴弹：

```
public GameObject grenade;
```

- 还要修改 **Start** 方法中的代码，以指定我们将带着榴弹发射器开始游戏，如下所示：

```
hasWeapon [WEAPON_GRENADE] = true;
```

- 您还可以在 **Start** 方法中添加以下行，以便我们一开始就拥有 10 个手榴弹。

```
ammos [WEAPON_GRENADE] = 10;
```

然后，我们只需添加代码来管理手榴弹。我们即将添加的代码将简单地检查我们是否有手榴弹及其相应的弹药。它还将实例化并将手榴弹推向空中。

- 请在 **Update** 函数中添加以下代码，位于处理枪支的代码之后（但在处理键 **F** 的条件语句内；如果不确定，您始终可以查看资源包中包含的解决方案代码）。

```
if (currentWeapon == WEAPON_GRENADE && ammos [WEAPON_GRENADE] >=1 && canShoot)
{
    ammos [currentWeapon]--;
    GameObject launcher = GameObject.Find("launcher");
    GameObject grenadeF = (GameObject) (Instantiate (grenade,
    launcher.transform.position, Quaternion.identity));
    grenadeF.GetComponent<Rigidbody>().AddForce(launcher.transform.forward*2000);
    canShoot = false;
    timer = 0.0f;
    timerStarted = true;
}
```

在前面的代码中：

- 我们检查是否选择了榴弹发射器以及是否有足够的弹药。
- 然后，我们减少相应的弹药数量。
- 我们识别 **launcher** 对象。
- 我们创建对象 **grenade** 的一个新实例（即，一个公共变量，将在以后通过在 **检查器** 中将 **grenade** 对象拖放到其上来设置）。
- 然后，新的弹丸使用方法 **AddForce** 推进。

完成此操作后，您可以：

- 保存您的代码。
- 通过将 **grenade** 对象拖到 **项目** 窗口来创建一个新的手榴弹预制体。

- 完成此操作后，我们可以停用场景中已存在的手榴弹对象。

- 我们还可以选择对象 FirstPersonCharacter，并将预制体手榴弹（来自项目窗口）拖放到附加到对象 FirstPersonCharacter 的脚本 ManageWeapons 的名为 grenade 的字段中。完成此操作后，您现在可以测试场景、在武器之间切换，并检查是否可以投掷手榴弹。

之后，我们只需创建一个爆炸，并检查其他对象是否靠近手榴弹。为此，我们将创建一个新脚本，该脚本将附加到已实例化的手榴弹上。

- 请创建一个名为 Grenade 的新 C# 脚本。

```
public class Grenade : MonoBehaviour {
public float grenadeTimer;
public bool grenadeTimerStarted;
public float grenadeTimerLimit;
public bool grenadeExplode;
public GameObject explosion;
private float radius = 5.0f;
private float power = 500.0f;
private float timer;
private float explosionTime;
private bool hasExploded;
}
```

在前面的脚本中，我们声明了几个控制和发射手榴弹所需的变量：用于确定手榴弹何时应爆炸的变量（例如 grenadeTimer、grenadeTimerStarted 和 grenadeTimerLimit）、用于检查手榴弹是否已爆炸的变量（grenadeExploded）、爆炸将影响对象的半径以及爆炸的威力。

- 然后，我们可以按如下方式修改 Start 方法：

```
private void Start()
{
timer = 0.0f; explosionTime = 2.0f;
hasExploded = false;
}
```

在前面的代码中：

- 我们将爆炸时间设置为 2 秒，以便手榴弹在推进两秒后爆炸。
- 我们还指定它尚未爆炸。

