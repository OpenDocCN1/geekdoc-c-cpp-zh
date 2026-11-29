

- 6. 从事件蓝图更新动画的白色输出执行引脚拖出，并搜索“UpdateAnimationProperties”。选择我们的 BlueprintCallable 函数。

![](img/a1b5599f48baeb859393ce93e4e978a5_270_0.png)

图 7.35: 在事件图中调用更新动画属性

现在，每一帧都会调用更新动画属性，我们在 MainAnimInstance.cpp 中添加到该函数中的 C++ 代码将运行，更新 MovementSpeed 和 bIsInAir 变量。

现在我们可以访问所需的信息，为状态机提供逻辑，使其知道何时在状态之间转换。我们现在将填充此逻辑。

## 为状态机中的转换规则提供逻辑

返回动画蓝图中的 AnimGraph，进入地面移动状态机，并将鼠标光标悬停在 Idle 和 JogStart 状态之间的转换规则上。将弹出一个显示“Idle to JogStart”的窗口，并显示 False，表明该转换规则永远不会成功。

- 1. 双击圆形图标以进入转换规则。

![](img/a1b5599f48baeb859393ce93e4e978a5_270_1.png)

图 7.36: Idle 和 JogStart 状态之间的转换规则

- 2. 在转换规则内，右键单击并搜索“movement speed”，选择 Get Movement Speed 以获取 Movement Speed 变量的节点。

- 3. 对“is in air”执行相同操作。这些值可访问是因为我们在 MainAnimInstance.h 的 UPROPERTY 宏中为这些变量提供了 BlueprintReadOnly 说明符。

- 4. 从 Movement Speed 的绿色输出引脚拖出，搜索大于号（ > ）并选择 float > float。这将创建一个节点，该节点接受两个 float 输入，如果第一个大于第二个，则返回 true。

从 Movement Speed 连接到第一个节点的绿色线将导致 Movement Speed 的值作为第一个输入传入。如果将第二个输入留空，则会传入默认值零，因此该节点检查 Movement Speed 是否大于零，如果是则返回 true，否则返回 false。

- 5. 从 Is In Air 的红色输出引脚拖出（请记住，暴露给蓝图的布尔变量在名称开头不会显示前缀“b”），并搜索逻辑非符号（!）。选择 NOT Boolean。

这将创建一个 NOT 节点，它接受布尔值作为输入，并返回相反的值作为输出。因此，如果角色在空中，Is In Air 的值将为 true，NOT 节点将返回 false。同样，如果角色不在空中（即在地面上），Is In Air 的值将为 false，NOT 节点将返回 true。我们只有在两者都为 true 时才希望进入从 Idle 到 JogStart 的转换，即 Movement Speed 大于零且角色不在空中。我们可以通过 AND 布尔节点实现这一点。从 float > float 节点的红色输出引脚拖出，搜索“and”并选择 AND Boolean。该节点将接受两个布尔输入，仅当两者都为 true 时才返回 true。如果其中一个或两者都为 false，该节点将返回 false。确保 float > float 和 NOT 节点的两个布尔输出都连接到 AND 布尔节点，并且 AND 布尔节点的输出连接到 Can Enter Transition 节点，如下图所示。

![](img/a1b5599f48baeb859393ce93e4e978a5_272_0.png)

图 7.37: 从 Idle 状态到 JogStart 状态的转换规则

现在，对于从 JogStart 到 Run 状态的转换，我们希望转换立即发生，一旦 JogStart 动画完成一定比例。

- 6. 我们可以通过单击转换规则，在详细信息面板的“转换”下，勾选“基于状态中的序列播放器的自动规则”旁边的复选框来配置此设置。在混合设置中，将 Duration 设置为 0.8。现在，在 Jog_Fwd_Start 动画大约 80% 处，动画将开始淡入我们在 Run 状态中分配的 Jog_Fwd 动画。

- 7. 现在，对于 Run 和 JogStop 状态之间的转换规则，我们希望在不再加速时进行转换。双击此转换规则，右键单击并搜索“is accelerating”，选择 Get Is Accelerating。从此节点拖出，输入“not”并选择 NOT Boolean，然后将 NOT 节点的输出引脚连接到 Can Enter Transition。

![](img/a1b5599f48baeb859393ce93e4e978a5_272_1.png)

图 7.38: 从 Run 状态到 JogStop 状态的转换规则

- 8. 现在选择 JogStop 和 Idle 之间的转换规则（单击），在详细信息面板的“转换”下，勾选“基于状态中的序列播放器的自动规则”旁边的复选框，并将混合设置下的 Duration 设置为 0.4。当 Jog_Fwd_Stop 动画完成 40% 时，这将在状态之间进行转换。此外，我们要确保不在加速，因此将鼠标悬停在 JogStop 状态的边框上，拖出并连接另一条箭头到 Idle 状态。

![](img/a1b5599f48baeb859393ce93e4e978a5_273_0.png)

图 7.39: 第二个转换规则

确保您选择了新的转换规则图标，以便可以确定在详细信息面板中未勾选“基于状态中的序列播放器的自动规则”复选框。

- 9. 对于这个第二个转换规则，双击其圆形图标，右键单击并搜索“is accelerating”，选择 Get Is Accelerating，并将其连接到 Can Enter Transition，如下图所示。

![](img/a1b5599f48baeb859393ce93e4e978a5_273_1.png)

图 7.40: JogStop 状态和 Idle 状态之间的转换规则

您可能会想知道，为什么在从 JogStop 过渡到 Idle 状态时要确保我们正在加速。事实是，如果对象的速度在变化，则该对象的加速度向量将非零。这就是加速度的定义：对象速度的变化。因此，如果对象静止或以恒定速度行驶，其加速度为零。但如果对象正在加速或减速，其加速度为非零。因此，我们要确保在决定是否过渡回 Idle 状态时，角色确实正在减速。

最后，我们可以调整一些参数，使这些动画看起来更灵活一些。双击 JogStart 状态以进入它，然后单击 Jog_Fwd_Start。在详细信息面板的“设置”下，将 Start Position 值设置为 0.32。这将导致从动画 32% 的位置开始播放，从而从动画开头削减一小段时间。进入 JogStop 状态，对 Jog_Fwd_Stop 执行相同操作，但使用值 0.6。如果动画原本看起来不太对劲，开发者可以做这些事情。

现在，代码已编译，我们可以将 MainAnim_BP 动画蓝图分配给角色。打开 MainCharacter_BP 蓝图，选择 Mesh，在详细信息面板的“动画”部分中，将 Animation Mode 设置为 Use Animation Blueprint，并将 Anim Class 设置为 MainAnim_BP。

进入关卡编辑器，按下 Play 并与角色一起跑动！角色将播放跑步和停止的正确动画。

现在，如果没有使用 A、D、左和右键向侧面移动的能力，这将运行良好。请注意，使用这些键时，角色会向侧面移动，但网格继续朝向摄像机的方向。这不理想，因此我们需要一种更复杂的方法来处理 MoveForward 和 MoveRight 函数。让我们现在修复这个问题。

## 创建更复杂的 MoveForward 和 MoveRight 函数

我们已经看到可以使用鼠标来控制控制器的旋转。然而，我们希望角色能够朝向其自身移动方向移动，而不考虑控制器的方向，因此我们将对代码进行以下更改。

