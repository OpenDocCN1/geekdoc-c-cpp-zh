
- 参数应按如下列出：

![](img/1505e1cd164d9e83b2232566fbbd627b_232_0.png)

图 5-29: Animator 控制器的参数

完成此操作后，我们只需确保刚刚定义的参数（即，withinArmsReach）从我们的脚本中触发。

- 请打开脚本 ControlNPCFSM。

- 在脚本开头添加以下代码（即，在声明其他变量且在类内的位置）。

```
private float distance;
```

在前面的代码中，我们声明了变量 distance；它将用于检测 NPC 是否靠近玩家。

在 Update 方法开头添加以下代码（新代码加粗）。

```
void Update ()
{
    distance = Vector3.Distance(gameObject.transform.position, GameObject.Find
("FPSController").transform.position);
    bool withinReach, closeToPlayer;
    withinReach = (distance < 1.5f);
    anim.SetBool("withinArmsReach", withinReach);
}
```

在前面的代码中：

- 我们计算玩家和 NPC 之间的距离。

- 我们声明一个布尔变量（withinReach），然后设置其值。

- 如果 NPC 和玩家之间的距离小于 1.5 米，变量 withinReach 将为 true。

- 然后我们使用这个布尔变量为 Animator 控制器设置参数。

差不多就这样！

现在你可以运行场景并检查：如果你走到 NPC 面前，它会先朝你走来；然后，当足够近时，NPC 应该开始出拳。

![](img/1505e1cd164d9e83b2232566fbbd627b_233_0.png)

图 5-30: NPC 的近距离攻击

## 让 NPC 更智能

目前，当 NPC 跟随玩家并失去玩家的视线时，它会停止。为了使此行为更加真实，我们可以修改游戏，使 NPC 跟随玩家，并继续朝着他的/她的方向前进，即使它已经失去了玩家的视线。因此，我们将使用 Navmesh 的概念。使用 Navmesh，你可以要求 Unity 在一个对象（即，通常称为 Navmesh 代理）和一个目标之间计算路径。

首先，我们将删除从状态 FOLLOW_PLAYER 到状态 IDLE 的过渡，因为 NPC 将继续跟随玩家。

- 请单击对象 NPC1。
- 打开 Animator 窗口。
- 单击从状态 FOLLOW_PLAYER 到状态 IDLE 的过渡。
- 在键盘上按 DELETE 键（Mac 用户按 CTRL + DELETE）。
- 将出现一个新窗口，要求你确认选择。

![](img/1505e1cd164d9e83b2232566fbbd627b_234_0.png)

图 5-31: 删除从 FOLLOW_PLAYER 到 IDLE 的过渡

- 单击 Delete 以确认你要删除此状态。

完成此操作后，Animator 窗口应如下所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_235_0.png)

图 5-32: 删除过渡后的 Animator 窗口

既然过渡已删除，是时候为我们的 NPC 添加“智能”导航功能了。那么，让我们为 NPC 添加一些导航功能。

- 请选择 NPC（即，对象 NPC1）。
- 向此对象添加 NavMeshAgent 组件（使用 Component | Navigation | NavMeshAgent）。
- 使用 Inspector 窗口，将此组件的 speed 属性修改为 1.0（即，行走速度）。

我们现在可以指定玩家在追逐目标时可以行走或避开的对象；为此，我们将使用 Navigation 窗口。

- 请打开 Navigation 窗口（Window | Navigation）。
- 然后，使用 Hierarchy 窗口，选择你创建的地面和墙壁。

![](img/1505e1cd164d9e83b2232566fbbd627b_235_1.png)

图 5-33: 选择要避开的对象

- 完成此操作后，使用 **Navigation** 窗口，在标记为 **Object** 的选项卡中，单击选项 **Navigation Static**。

![](img/1505e1cd164d9e83b2232566fbbd627b_236_0.png)

图 5-34: 选择导航类型

- 如果出现标记为 **Change Static Flags** 的窗口，请选择选项 **Yes Change Children**。

![](img/1505e1cd164d9e83b2232566fbbd627b_236_1.png)

图 5-35: 将导航设置应用于子对象

- 完成此操作后，只需单击 **Navigation** 窗口右下角的 **Bake** 按钮。

![](img/1505e1cd164d9e83b2232566fbbd627b_236_2.png)

图 5-36: 烘焙场景

- 烘焙过程完成后，你的场景看起来会有所不同，因为它包含 Unity 计算的一些网格，用于为我们的 NPC 定义可能的路径。

![](img/1505e1cd164d9e83b2232566fbbd627b_237_0.png)

图 5-37: 烘焙过程完成后查看场景

完成此操作后，我们只需修改脚本 ControlNPCFSM。

- 请打开脚本 ControlNPCFSM。
- 按如下方式修改 Update 方法中的代码（新代码加粗）。

```
if (info.IsName("IDLE"))
{
    GetComponent<NavMeshAgent>().Stop();
    print("We are in the IDLE state");
}
else if (info.IsName("ATTACK_CLOSE_RANGE"))
{
    GetComponent<NavMeshAgent>().Stop();
}
else if (info.IsName("FOLLOW_PLAYER"))
{
    GetComponent<NavMeshAgent>().destination
    = GameObject.Find("playerMiddle").transform.position;
    GetComponent<NavMeshAgent>().Resume();
    //You can delete the code that was in this section previously
}
```

在前面的代码中：

- 我们使用代码 GetComponent<NavMeshAgent>().Stop()，以便 NPC 在处于 IDLE 或 FOLLOW_PLAYER 状态时停止向玩家导航。

- 如果 NPC 处于 FOLLOW_PLAYER 状态，我们将目标（目标位置）设置为玩家，然后恢复导航。

请运行场景，检查在失去玩家视线后（例如，在躲到墙后面之后），NPC 仍然能够跟踪玩家并跟随他/她。

## 为玩家添加武器

此时，NPC 有一个简单的行为：一旦玩家进入视野，它就会跟随玩家，并在足够近时最终出拳。因此，我们可以在这个阶段开始为玩家装备武器，以便其可以使用和管理武器，使用我们在前面章节中创建的代码和预制体。为此，并且为了备份我们在前一章中创建的脚本，我们将执行一系列脚本复制。

- 请复制脚本 ManageWeapons，并将其命名为 ManageWeapons2。

- 打开此脚本（即，ManageWeapons2），并按如下方式更改其中的类名。

- 替换以下代码....

```
public class ManageWeapons : MonoBehaviour
```

- ...替换为以下代码（更改加粗）...

```
public class ManageWeapons2 : MonoBehaviour
```

- 我们需要更改其中的类名，以避免与我们已经在文件 ManageWeapons.cs 中定义的类 ManageWeapons 冲突。

> 如果在更改文件名后省略更改其中的类名，Unity 可能会显示一条消息，说“The namespace global already contains a definition for...”。这条消息意味着该类之前已经定义过，并且存在潜在冲突。

- 请对脚本 ManageNPC、ManageCollisionWithPlayer 和 Grenade 执行相同操作：复制这些脚本，在副本名称中添加 2，并也更改其中的类名。

- 完成这些修改后，你应该有三个额外的脚本：ManageNPC2、ManageCollisionWithPlayer2 和 Grenade2。

- 为了清晰起见，你可以将这些脚本添加到一个新文件夹中，例如 FSM，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_240_0.png)

图 5-38: 复制 C# 文件

- 创建一个新的 RawImage 对象（Game Object | UI | Raw Image）。

- 使用你在上一章中使用的准星纹理，作为该对象的纹理。

- 确保准星居中（即，显示在屏幕中间）；例如，你可以将其参数 PosX 和 PosY 设置为 0。

完成此操作后，是时候为玩家添加武器了：

- 将脚本 ManageWeapons2 拖放到对象 FirstPersonCharacter 上。

- 打开此脚本（ManageWeapons2），并替换 Update 方法中的以下代码：

```
objectTargeted.GetComponent<ManageNPC>().gotHit();
```

- ...替换为以下代码...

```
objectTargeted.GetComponent<ManageNPC2>().gotHit();
```

- 完成此操作后，选择对象 FirstPersonCharacter，并使用 Inspector 窗口，聚焦于组件 ManageWeapons2，将字段 grenade 和 sparksAtImpact 的预制体分别设置为预制体 grenade 和 smoke。你可以通过单击要更改的变量右侧的圆圈，然后搜索并选择相应的预制体来设置这些内容，就像你在前面的部分中所做的那样。
