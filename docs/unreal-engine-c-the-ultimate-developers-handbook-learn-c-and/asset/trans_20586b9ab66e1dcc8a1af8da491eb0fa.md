

![](img/a1b5599f48baeb859393ce93e4e978a5_259_0.png)

图 7.25：在类创建向导中显示所有类

现在您可以看到可以用作新 C++ 类基础的所有类。在搜索栏中，输入“AnimInstance”，并选择 AnimInstance。

![](img/a1b5599f48baeb859393ce93e4e978a5_259_1.png)

图 7.26：AnimInstance 类

单击 Next，并将类命名为 MainAnimInstance。单击 Create Class，允许 Visual Studio 生成类文件。接下来，导航到第 7 章文件夹，右键单击，然后选择 Animation -> Animation Blueprint。

![](img/a1b5599f48baeb859393ce93e4e978a5_259_2.png)

图 7.27：创建动画蓝图

系统将提示您选择父类。选择 MainAnimInstance，即我们刚刚创建的 C++ 类。对于 Skeleton，请选择 S_Countess_Skeleton，即分配给我们 Countess 骨骼网格的骨架。（如果不确定，可以通过打开 SM_Countess 资产，在资产详细信息中向下滚动到 Mesh 部分，查看分配给 Skeleton 项的骨架来验证这是否确实是正确的骨架。）

![](img/a1b5599f48baeb859393ce93e4e978a5_260_0.png)

图 7.28：创建动画蓝图

将此新资产重命名为 MainAnim_BP，并双击它以打开它。您将看到中间部分有两个选项卡：Event Graph 和 Anim Graph。我们将首先访问 Anim Graph，在其中创建一个状态机——一种由状态组成的系统，每个状态都可以根据某些逻辑到达。每个状态将确定应为我们的网格播放哪些动画。

## 创建状态机

在 Anim Graph 中，您将看到一个 Output Pose 节点。该节点接收角色应处于姿势的信息。我们可以通过创建状态机来提供此信息。在图中右键单击，输入“State Machine”，然后选择 Add New State Machine。将创建一个新节点。单击其标题 New State Machine，并将其重命名为 Ground Locomotion。从 humanoid 输出引脚单击并拖出，将其连接到 Output Pose 上的 humanoid 输入引脚。结果应如下所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_261_0.png)

图 7.29：添加新状态机

我们将确定状态机可以处于哪些状态，以及它如何在这些状态之间转换。双击 Ground Locomotion 节点以打开状态机。将有一个单一的 Entry 节点，带有一个输出引脚。单击并拖离此引脚并释放，然后选择 Add State... 以创建新状态。状态的名称将被高亮显示，您可以对其重命名。将其重命名为 Idle。双击 Idle 状态以打开它。请注意，之前标记为 AnimGraph 的选项卡现在显示为 Idle (state)。其下方是一条条带，显示您在动画蓝图的层中深入了多深：首先进入 AnimGraph，然后是 Ground Locomotion 状态机，接着是 Idle 状态。您可以单击此条带上的 Ground Locomotion 或 AnimGraph 以返回到相应的层。

![](img/a1b5599f48baeb859393ce93e4e978a5_261_1.png)

图 7.30：在 AnimGraph 层之间导航

在 Idle 状态中，单击屏幕右下角的 Asset Browser 选项卡，找到 Idle_Relaxed 动画。将其拖入并将其输出引脚与 Output Animation Pose 引脚连接。

![](img/a1b5599f48baeb859393ce93e4e978a5_261_2.png)

图 7.31：将闲置动画添加到 Idle 状态

现在单击图表顶部黑色条带上的 Ground Locomotion 以退出此状态并返回到 Ground Locomotion 状态机。将鼠标光标悬停在 Idle State 节点的灰色边框上，并注意它会高亮显示。

![](img/a1b5599f48baeb859393ce93e4e978a5_262_0.png)

单击并拖离边框，选择 Add State... 并创建另一个状态。重复此过程，直到您拥有以下状态机：

![](img/a1b5599f48baeb859393ce93e4e978a5_262_1.png)

确保所有箭头都指向正确的方向。这些状态中的每一个都将向动画姿势提供不同的动画信息。连接箭头上的圆形图标称为转换规则——它们将包含确定其箭头指向的状态是否应进入的逻辑。重复双击状态并为其拖入动画的过程。对 JogStart 状态使用动画 Jog_Fwd_Start，对 Run 状态使用 Jog_Fwd，对 JogStop 状态使用 Jog_Fwd_Stop。确保连接输出和输入引脚，如图 7.31 中对闲置动画所做的那样。

将分配给网格的动画将由状态机在任何给定时间点所处的状态决定。默认情况下，将进入 Idle 状态，因为它连接到 Entry 节点。如果不在连接状态的每个箭头关联的转换规则中输入任何逻辑，状态机将简单地停留在 Idle 状态，因此 Idle_Relaxed 动画将是唯一播放的动画。那么，我们如何确定状态机何时应从 Idle 状态转换到 JogStart 状态？确定角色是否应播放跑步动画的最简单方法是检查其移动速度。如果速度为零，角色应播放 Idle_Relaxed 动画。但如果角色的速度不为零，则它一定在移动，因此应播放跑步动画。我们将从 MainAnimInstance C++ 类中获取此信息，并从 MainAnim_BP 蓝图中访问它。

## 在 MainAnimInstance 类中获取移动信息

返回 Visual Studio。我们现在将为角色编码获取移动信息的功能。

- 1. 打开 MainAnimInstance.h。在 GENERATED_BODY() 正下方，添加：

```cpp
public:
virtual void NativeInitializeAnimation() override;

UFUNCTION(BlueprintCallable, Category = AnimationProperties)
void UpdateAnimationProperties();

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Movement)
float MovementSpeed;

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Movement)
bool bIsInAir;

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Movement)
bool bIsAccelerating;

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Movement)
class APawn* Pawn;

UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Movement)
class AMainCharacter* Main;
```

我们创建一个 public 部分，以便我们的 UPROPERTY 宏说明符兼容。首先，我们为虚函数 NativeInitializeAnimation 声明一个重写，它类似于 Actor 类中的 BeginPlay：它在游戏开始时只调用一次。我们不为该函数添加 UFUNCTION 宏，因为我们只希望从 C++ 内部调用它。接下来，我们声明一个名为 UpdateAnimationProperties 的函数。我们使用 UFUNCTION 宏标记它，传入 BlueprintCallable，从而使该函数可以从蓝图中调用（有关 BlueprintCallable 说明符的更多信息，请参见第 5 章 – Actor 类）。我们将从 MainAnim_BP 动画蓝图中每帧调用此函数。然后，我们声明一个名为 MovementSpeed 的 float 变量，将其设为 VisibleAnywhere 和 BlueprintReadOnly。我们将无法在详细信息面板中编辑该变量，也无法在蓝图中设置它，因为在游戏运行时，我们只希望 C++ 代码修改它，尽管我们可以在蓝图中看到它。我们创建了一个名为 bIsInAir 的 bool 变量，当角色在空中时将其设为 true，当角色在地面上时将其设为 false。我们为它赋予了与 MovementSpeed 相同的 UPROPERTY 说明符，原因相同。我们还希望知道角色何时在加速，因此我们创建了一个名为 bIsAccelerating 的 bool 变量。最后，我们声明一个类型为 APawn 的变量，以存储当前正在使用此

