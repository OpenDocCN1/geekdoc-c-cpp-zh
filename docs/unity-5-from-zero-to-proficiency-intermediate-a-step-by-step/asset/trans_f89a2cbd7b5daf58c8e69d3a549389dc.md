

```
direction = (GameObject.Find("FPSController").transform.position -
transform.position).normalized;
isInTheFieldOfView = (Vector3.Dot(transform.forward.normalized, direction) >
.7);
Debug.DrawRay(transform.position, direction * 100, Color.green);
Debug.DrawRay(transform.position, transform.forward * 100, Color.blue);
if (Physics.Raycast(transform.position, direction * 100, out hit))
{
if (hit.collider.gameObject.tag == "Player") noObjectBetweenNPCAndPlayer
= true;
else noObjectBetweenNPCAndPlayer = false;
}
if (noObjectBetweenNPCAndPlayer && isInTheFieldOfView)
{
anim.SetBool ("canSeePlayer", true);
transform.LookAt(GameObject.Find("playerMiddle").transform);
}
else anim.SetBool ("canSeePlayer", false);
```

在上述代码中：

- 我们将变量 **direction** 设置为玩家与NPC之间的方向。
- 然后，如果NPC方向与向量方向（即NPC需要面向玩家时的方向）之间的点积在0.7到1之间，我们将变量 **isInTheFieldOfView** 设置为true。请注意，我们使用归一化向量，因此点积只能在-1到1之间。
- 我们还投射了两条射线，你可以在场景视图中看到：一条沿NPC方向（即前向），另一条从NPC指向玩家。
- 完成此操作后，我们在NPC和玩家之间投射一条射线。
- 因此，如果这条射线与NPC对象发生碰撞，我们知道NPC和玩家之间没有任何东西。
- 最后，如果NPC和玩家之间没有对象且玩家在视野内，我们将动画参数设置为true，否则设置为false。

最后，我们还可以注释之前用于检测玩家是否在视线内的代码，如下所示，在 **Update** 方法中。

```
/*
objectInSight = "";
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
*/
```

现在你可以运行场景；如果你愿意，可以同时查看场景视图和游戏视图；当你移动玩家时，观察从NPC发出的两条射线及其之间的角度，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_268_0.png)

- 一旦你进入NPC视野内的45度角范围，NPC将开始跟随你。

由此可见，简单的代数可以非常有助于解决游戏设计中提出的一些挑战，而点积在视野情况下非常有用。

## 当玩家被击中时添加屏幕闪烁

由于NPC可以瞄准我们，添加反馈以指示我们何时被NPC击中将非常棒。实现此目的的常见方法之一是添加屏幕闪烁；即屏幕短暂闪烁为红色的时刻。实现此效果有很多方法，其中之一是创建纹理或颜色材质，并快速将其alpha（即透明度）值从不透明淡化为完全透明。

因此，这里我们将使用UI Image组件来实现此效果。

- 请创建一个新的UI Image对象。
- 将其重命名为screenFlash。

请按以下方式更改其Rect Transform属性：

- 类型：Stretch/Stretch。
- 左：0。
- 顶部：0。
- 位置Z：0。
- 右：1。
- 底部：1。

![](img/1505e1cd164d9e83b2232566fbbd627b_269_0.png)

图5-61：修改UI Image的属性

这将确保图像填满屏幕。

- 请将其颜色更改为红色，透明度更改为100%（Alpha = 0）。透明度属性在第二个图中标记为A。

![](img/1505e1cd164d9e83b2232566fbbd627b_270_0.png)

图5-62：更改UI Image的颜色和透明度（第1部分）

![](img/1505e1cd164d9e83b2232566fbbd627b_270_1.png)

图5-63：更改UI Image的颜色和透明度（第2部分）

我们现在将修改脚本ManagePlayerHealth，以便每当玩家被击中时，此红色屏幕会短暂出现。

- 请打开脚本ManagePlayerHealth，并在开头添加以下代码。

```
public float screenAlpha;
public bool screenFlashBool;
```

- 然后在方法decreaseHealth的末尾添加以下代码。

```
screenFlash();
```

- 将以下内容添加到Start方法中。

```
alpha = 0;
GameObject.Find("screenFlash").GetComponent<Image>().color = new Color(1,0,0,alpha);
screenFlashBool = false;
```

在上述代码中，我们使用RGB代码（即，红色=1，绿色=0，蓝色=0）将 **screenFlash** 对象的颜色设置为红色，并将其alpha值设置为0（即，透明）。此处的RGB值已归一化；这意味着值将在0到1之间。

- 在类末尾添加以下方法：

```
private void screenFlash ()
{
    screenFlashBool = true;
    alpha = 1.0f;
    print ("Screen Flash");
}
```

在上述代码中，我们指定屏幕闪烁效果应开始，然后将 **screenFlash** 对象的 **alpha** 值设置为 **1**（即，它最初将是不透明的，并逐渐变为透明）。

- 最后，将以下代码添加到 **Update** 方法中。

```
if (screenFlashBool)
{
    alpha -= Time.deltaTime;
    GameObject.Find("screenFlash").GetComponent<Image>().color = new Color(1,0,0,alpha);
    if (alpha <=0)
    {
        screenFlashBool = false;
        alpha = 0;
    }
}
```

在上述代码中：

- 我们减少 **screenFlash** 对象的alpha值。
- 当此值达到 **0**（即，完全透明）时，可以停止屏幕闪烁效果。
- 请保存代码并检查每当玩家被击中时是否出现屏幕闪烁。

![](img/1505e1cd164d9e83b2232566fbbd627b_272_0.png)

图5-64：玩家即将被NPC击中

![](img/1505e1cd164d9e83b2232566fbbd627b_272_1.png)

图5-65：玩家被击中时显示屏幕闪烁

看起来一切正常，我们现在可以保存NPC并使用它创建预制体，以便以后阶段重复使用。

- 请将对象NPC1拖放到项目窗口。
- 将预制体重命名为npc_guard。
- 在层级窗口中，对象NPC1应变为名为npc_guard的对象。
- 在场景中多次拖放预制体npc_guard，并测试游戏。

## 创建新预制体

既然一切正常，我们可以使用一些以后可能重复使用的对象来创建预制体。

然后我们可以创建对象组：

- 请将Canvas对象重命名为UI（假设你已在此画布中创建了所有UI对象）；Unity通常默认将所有UI元素包含在同一画布对象中。
- 使用对象UI创建预制体（通过将此对象拖放到项目窗口），以便其元素可以在不同场景中重复使用。
- 你还可以基于对象FPSController创建一个新预制体（其默认名称将为FPSController；目前请为预制体保留此名称）。执行此操作时，请确保在名为Assets或你选择的其他文件夹中创建此预制体，以便以后可以轻松识别和使用此特定预制体。

> 如果你对对象npc_guard进行了任何修改，也可以更新其对应的预制体。

运行场景后，你可能会注意到某些NPC的枪支始终处于激活状态；这部分原因是，在最初创建场景时，只有一个NPC和一把枪；因此以下代码完全合理：

```
gun = GameObject.Find("hand_gun");
```

但是，随着添加更多NPC，将不可避免地有更多角色，因此会有更多名为hand_gun的对象。因此，我们需要确保在激活或禁用枪支时，我们操作的对象是附加了脚本ControlNPCFSM的NPC的子对象。为此，我们只需在脚本ControlNPCFSM中将之前的代码替换为以下代码：

```
gun = transform.Find("hand_gun").gameObject;
```

在上述代码中，我们专门针对名为hand_gun的对象，它是附加了脚本的NPC的子对象。

请修改脚本，保存它，并测试场景。

