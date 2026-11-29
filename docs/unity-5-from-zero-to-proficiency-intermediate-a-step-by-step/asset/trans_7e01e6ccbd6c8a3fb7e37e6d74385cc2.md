

## 将过渡与对象移动相关联

在这个阶段，我假设你觉得从脚本控制参数很容易。然而，我们现在可以做的是，根据 Animator Controller 来字面意义上控制对象的移动。因此，我们将使用已经创建的控制器，并修改相关脚本，使得：

- NPC 暂时将由一个立方体表示。
- NPC 在场景开始时将处于空闲状态。
- 从 NPC 发出（或投射）一条指向前方的射线。
- 如果这条射线检测到玩家，那么 NPC 将开始朝向玩家的方向看，然后朝其方向移动。
- 每当 NPC 丢失玩家的视线时，它将在原地停止。

所以这是一个非常简单的行为，作为起点，我们随后将对其进行自定义以添加更多状态。那么让我们开始吧！

- 请为场景创建一个地面：创建一个新盒子，位置在 (0,0,0)，在 x 轴和 z 轴上缩放 100 倍，并使用你选择的纹理。
- 修改此场景的环境光，使其为浅色（Window | Lighting）。
- 创建一个新立方体，为其应用一种颜色（例如，绿色），将其重命名为 NPC，并将其放置在地面上方。
- 从文件夹 Standard Assets | Characters | FirstPersonCharacter | Prefab 向场景添加一个 FPSController 预制体。
- 将标签 Player 分配给此对象。
- 停用对象 Main Camera 以及对象 testFSM。
- 选择 NPC 对象，为其添加一个 Animator 组件（Component | Miscellaneous | Animator），并将 Project 窗口中的 guard 动画控制器拖放到 NPC 对象的 Animator 组件名为 Controller 的字段中，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_219_0.png)

图 5-16：添加名为 guard 的 Animator Controller（第 1 部分）

![](img/1505e1cd164d9e83b2232566fbbd627b_219_1.png)

图 5-17：添加名为 guard 的 Animator Controller（第 2 部分）

- 将脚本 ControlNPCFSM 添加到 NPC 对象（即，将此脚本拖放到 NPC 对象上）。

现在我们的 NPC 已经与 Animator Controller 关联；它包含一个 Animator 组件，由 guard Animator Controller 控制，并且还包含我们将用来访问 Animator Controller 的脚本 ControlNPCFSM。

我们将现在修改此脚本以创建射线投射，并根据玩家是否在视线内更改 Animator Controller 的参数。

- 请打开脚本 ControlNPCFSM。
- 在类的开头添加以下代码（新代码为粗体）。

```
public class ControlNPCFSM : MonoBehaviour {
private Animator anim;
private Ray ray;
private RaycastHit hit;
private AnimatorStateInfo info;
private string objectInSight;
}
```

在之前的代码中，我们声明了五个变量：

- 变量 anim 将用于关联到 NPC 对象的 Animator Controller 组件。
- 变量 ray 将用于投射射线并检测前方的对象。
- 变量 hit 将用于收集射线投射与前方对象之间碰撞的信息。
- 变量 info 将用于确定我们 Animator Controller 的当前状态。
- 变量 objectInSight 用于存储当前在视线内的对象的标签（如果有的话）。

接下来，让我们通过在 Update 方法中添加以下代码来修改它（在方法末尾）。

```
ray.origin = transform.position;
ray.direction = transform.forward;
info = anim.GetCurrentAnimatorStateInfo(0);
objectInSight = "";
```

在之前的代码中：

- 我们设置射线的原点。在此情况下，它将从 NPC 的位置发出（即，链接到此脚本）。
- 然后我们设置射线的方向（即，向前）。
- 然后我们初始化变量 info。通过使用方法 GetCurrentAnimatorStateInfo(0) 访问 Animator Controller 的当前状态。请注意，参数 0 指的是 Animator Controller 的第一层。

对于特定的 **动画控制器** 可以有多个层，在我们的例子中，只使用了一个（即第一个）。层数可以通过 **动画器** 窗口中的 **图层** 选项卡进行检查，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_221_0.png)

- 在上图中，此 **动画控制器** 只有一个层，并且它被称为 **基础图层**。

请在 **Update** 方法中我们添加的代码之后添加以下代码：

```
Debug.DrawRay (ray.origin, ray.direction * 100, Color.red);
if (Physics.Raycast(ray.origin, ray.direction * 100, out hit))
{
    objectInSight = hit.collider.gameObject.tag;
    print ("Object in Sight" + objectInSight);
    if (objectInSight == "Player")
    {
        anim.SetBool ("canSeePlayer",true);
        print ("Just saw the Player");
    }
}
```

在之前的代码中：

- 我们使用之前定义的射线，并为了调试目的投射它（即，仅在 **场景** 视图中可见），使用方法 **Debug.DrawLine**。同样，这仅用于调试目的，以直观地检查射线是否指向正确方向。
- 之后，我们使用语法 **Physics.Raycast** 投射一条射线；这会从 NPC 向前投射一条射线。
- 如果射线击中一个碰撞体，我们保存 NPC 前方对象的标签并打印它。
- 然后我们检查视线内对象的名称（如果有）。

- 如果这是玩家，那么我们将参数 canSeePlayer 更改为 true，并在控制台窗口中打印一条消息。

请在最后一段代码之后添加以下代码（即，在 Update 方法的末尾）。

```
if (info.IsName("IDLE"))
{
    print("We are in the IDLE state");
}
```

在之前的代码中：

- 使用变量 info，它指向 Animator Controller 的状态，我们检查当前状态是否为 IDLE；如果是这种情况，我们只需打印文本 “We are in the IDLE state”。

我们快完成了，我们只需要在你刚刚添加的代码之后包含以下代码：

```
else if (info.IsName("FOLLOW_PLAYER"))
{
    transform.LookAt(GameObject.Find("FPSController").transform);
    if (objectInSight != "Player")
    {
        anim.SetBool ("canSeePlayer",false);
        print ("Just lost sight of the Player");
    }
    else
    {
        transform.Translate(Vector3.forward * Time.deltaTime);
    }
    print("We are in the FOLLOW_PLAYER state");
}
```

在之前的代码中：

- 我们使用与之前的 if 语句相同的方法，通过测试玩家是否在视线内。
- 我们使用方法 LookAt 朝向玩家的方向看。
- 如果玩家不在视线内，则参数 canSeePlayer 被设置为 false。
- 否则，NPC 将以每秒 1 米的速度开始朝玩家移动。

你可以注释或删除检测玩家是否按下 I 或 J 键的代码，因为我们现在将基于视线触发事件。

我们需要做的最后一件事之一是向场景添加一堵墙，以便我们可以创建一种情况：当 NPC 跟随玩家时，它会丢失玩家的视线。

- 请创建一个立方体，并将其添加到场景，确保它略高于地面，足够高（例如，y 轴缩放为 4），并且足够宽（例如，x 轴缩放为 14）。
- 你也可以创建一个新材质（例如，蓝色）并将其应用到墙上。

完成此操作后，我们现在可以保存代码并运行场景以检查：

- NPC 跟随玩家，并在“看到”玩家后从 IDLE 状态过渡到 FOLLOW_PLAYER 状态。
- NPC 在丢失玩家视线后停止。

完成此操作后，我们将不再使用盒子来代表我们的 NPC，而是使用一个真实的动画角色。

## 将动画角色与 Mecanim 一起使用

在本节中，我们将用一个动画角色替换我们的立方体 NPC，并对我们的脚本进行一些修改。

首先，让我们导入动画角色：

- 在 Unity 中，在 Project 窗口中创建一个新文件夹（如果你愿意，以便更容易找到你的动画）（例如 military）。
- 在你的文件系统中，请找到资源包中名为 animations 的文件夹。然后在文件夹 animations 中找到名为 military 的文件夹。
- 将此文件夹的内容（即文件夹 military 中的所有文件）拖放到你的 Project 窗口中（例如，到你刚刚创建的新文件夹）。
- Unity 将导入这些资产。
- 如果出现标记为 NormalMap Settings 的窗口，你可以按下 Fix Now 选项，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_224_0.png)

图 5-19：修复导入模型的法线

这应该添加几个预制体和文件夹，我们将能够用于角色动画。

