


/** Camera boom positioning the camera behind the character */
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
class USpringArmComponent* CameraBoom;
```

```
/** Follow camera */
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
class UCameraComponent* FollowCamera;
```

首先，我们声明一个名为 CameraBoom 的 USpringArmComponent 类型变量，并将其设置为 VisibleAnywhere、BlueprintReadOnly，类别设为 Camera（类别的引号是可选的），并用 meta 说明符标记它，以允许在蓝图中访问私有成员。我们对摄像机组件也做同样的处理，为其赋予相同的 UPROPERTY 说明符。

- 2. 接下来，我们必须在构造函数中构造这些对象。在 PrimaryActorTick.bCanEverTick = true; 正下方，添加：

```
// Create a camera boom (pulls in towards the player if there is a collision)
CameraBoom = CreateDefaultSubobject<USpringArmComponent>(TEXT("CameraBoom"));
CameraBoom->SetupAttachment(RootComponent);
CameraBoom->TargetArmLength = 300.0f; // The camera follows at this distance behind the character
CameraBoom->bUsePawnControlRotation = true; // Rotate the arm based on the Controller
```

```
// Create a follow camera
FollowCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FollowCamera"));
FollowCamera->SetupAttachment(CameraBoom, USpringArmComponent::SocketName); // Attach the camera to the end of the boom and let the boom adjust to match the Controller orientation
FollowCamera->bUsePawnControlRotation = false; // Camera does not rotate relative to arm
```

我们首先使用 CreateDefaultSubobject 创建弹簧臂。然后我们使用 SetupAttachment 将其附加到 RootComponent，传入继承的变量 RootComponent，默认情况下它是胶囊组件。通过 CameraBoom 我们访问变量 TargetArmLength 并将其设置为 300.f，直接修改该变量。接下来，我们访问布尔变量 bUsePawnControlRotation。该变量设置弹簧臂随控制器的旋转一起跟随，我们将稍后解释。

摄像机组件的创建方式与弹簧臂组件相同。不过，我们将其附加到弹簧臂组件上。SetupAttachment 有一个接受两个参数的重载，如我们在第 6 章“Pawn 类”中所见。我们将其附加到弹簧臂末端名为 SocketName 的插槽上。还要注意，虽然弹簧臂组件被设置为使用控制器的旋转，但摄像机没有，因为我们为摄像机将 bUsePawnControlRotation 设置为 false。这是因为我们不希望摄像机随控制器一起旋转；我们只希望弹簧臂这样做，而摄像机会随弹簧臂一起移动。

- 3. 我们还必须在顶部的列表中添加以下包含：

```
#include "Camera/CameraComponent.h"
#include "GameFramework/SpringArmComponent.h"
```

现在我们的类 USpringArmComponent 和 UCameraComponent 不再未定义。

既然我们有了弹簧臂组件和摄像机组件，并且弹簧臂被设置为使用控制器的旋转，你可能在想这个神秘的控制器是什么。我们现在来解释。

## 控制器类

将控制器视为一个不可见的组件。它没有网格，或者说根本没有任何可视化表现。它就像一个幽灵，是 Pawn 的一部分，跟随其周围，但实际上它没有自己的位置。

不过，它确实有旋转。它可以朝向任何给定方向，并且可以接收允许其旋转的输入。如果控制器可以旋转，其他组件可以继承控制器的旋转，并与控制器朝向同一方向。这就是我们的弹簧臂组件即将要做的事情。

Character 类继承一个名为 Controller 的变量，类型为 AController。AController 是 APlayerController 的父类。Character 类被分配一个玩家控制器，即类型为 APlayerController 的对象，其值存储在 Controller 变量中。请记住，由于 APlayerController 是 AController 的子类，并且父类型的指针可以保存子类型对象的值。

由于我们可以访问玩家控制器，并且已经设置弹簧臂使用控制器的旋转，我们现在可以编程实现使用用户输入旋转控制器的功能。我们将使用鼠标来控制此移动。

我们需要添加轴映射来获取鼠标输入。我们现在就来做。

## 编程鼠标输入以旋转控制器

在“编辑” -> “项目设置” -> “输入”中，我们现在可以添加两个额外的轴映射：

![](img/a1b5599f48baeb859393ce93e4e978a5_255_0.png)

图 7.22：添加 Turn 和 LookUp 轴映射

将这些命名为 `Turn`，映射到 `Mouse X` 输入，以及 `LookUp`，映射到 `Mouse Y` 输入。我们将在 SetupPlayerInputComponent 中将这些绑定到回调函数。在 SetupPlayerInputComponent 的主体中，在我们对 MoveForward 和 MoveRight 的绑定下方，添加以下内容：

```
PlayerInputComponent->BindAxis("Turn", this,
&APawn::AddControllerYawInput);
PlayerInputComponent->BindAxis("LookUp", this,
&APawn::AddControllerPitchInput);
```

请注意，我们没有创建自己的自定义回调函数，而是选择直接调用 APawn::AddControllerYawInput 和 APawn::AddControllerPitchInput。这些函数旨在检查是否存在玩家控制器，如果存在，则分别向其旋转的偏航和俯仰分量添加输入。传递给这些函数的值来自鼠标的移动。鼠标移动每帧都会被测量，如果鼠标保持静止，传递的值将为零。但如果鼠标正在移动，值将非零，控制器因此会随之旋转。

现在，编译代码，并在 `MainCharacter_BP` 蓝图中，注意我们现在有一个弹簧臂和一个摄像机组件。选择弹簧臂，将其视为一条红线，在 `Viewport` 中将摄像机连接到网格。

![](img/a1b5599f48baeb859393ce93e4e978a5_257_0.png)

### 图 7.23：摄像机和弹簧臂组件

现在我们可以返回到 **关卡编辑器** 并按下 **开始游戏**，发现我们现在可以控制控制器的旋转，并且由于弹簧臂设置为继承其旋转，摄像机连接到弹簧臂，摄像机视图将随鼠标移动而旋转。你可能会注意到，向下拖动鼠标会导致摄像机向上看，这可能与你期望的相反。如果是这样，在 **项目设置 -> 输入** 中，只需将 **LookUp** 轴映射中 **Mouse Y** 的 Scale 值设置为 -1.0：

![](img/a1b5599f48baeb859393ce93e4e978a5_257_1.png)

### 图 7.24：将 Mouse Y 的 Scale 值设置为 -1.0

现在向下拖动鼠标会导致摄像机向下看。

我们已经看到，Character 类继承了 BeginPlay、Tick 和 SetupPlayerInputComponent 函数，就像 Pawn 类一样。我们看到 Character 类获得一个胶囊组件作为其根，并且在 Character 类中没有其他组件可以作为根。我们还看到 Character 类继承一个类型为 USkeletalMeshComponent 的 Mesh 变量，旨在容纳 Character 的可视化表示。我们将 SM_Countess 骨骼网格资产分配给此组件的骨骼网格成员。我们看到可以为我们的 Character 网格选择一个动画，我们选择了一个待机动画。然后我们编程实现了使用键盘输入移动，以及使用鼠标输入旋转控制器来旋转摄像机。我们看到 Controller 类是分配给 Character 的不可见组件，并且它有自己的旋转，我们使用它来旋转弹簧臂组件。因为我们将摄像机组件附加到弹簧臂组件的末端，所以当我们移动鼠标时，摄像机会随之旋转。

现在我们可以移动并旋转摄像机。但是我们的 Character 看起来很滑稽，她保持待机姿势在洞穴中滑行。我们希望在她移动时播放一些跑步动画，以使她看起来更真实。为此，我们必须创建一个动画蓝图，一个基于 AnimInstance C++ 类的蓝图。我们现在就来做。

## AnimInstance 与动画蓝图

我们将基于 AnimInstance C++ 类创建一个类，它将接收来自我们 Character 的信息。这些信息将用于确定在游戏过程中任何给定时间应该播放哪些动画。

### 基于 AnimInstance 创建类

在 **内容浏览器** 中，在 `C++ Classes -> FirstGame` 中，右键单击并选择 `New C++ Class`，在类创建向导中，勾选右上角显示 `Show All Classes` 的复选框。
