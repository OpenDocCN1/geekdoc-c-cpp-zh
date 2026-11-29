

ActorsOfClass 数组，即其中存储的第一个 ARotatingActor 对象。

调用此函数后，存储在 NavPath 中的返回对象将包含路径信息。该变量包含的一项是名为 PathPoints 的点列表。我们首先检查 PathPoints 是否包含元素，然后遍历它。PathPoints 中的每个元素都是一个 FVector，表示该路径点的位置。最后，为了可视化这些点，我们使用 DrawDebugSphere 在每个路径点的位置创建一个球体。

- 6. 在 MainCharacter.cpp 中，添加以下包含：

```cpp
#include "NavigationSystem.h"
#include "NavigationPath.h"
```

这将使我们能够使用 UNavigationSystemV1 和 UNavigationPath（NavPath 的类型）类型。

现在，编译此代码并点击播放。应该会出现红色调试球体，从角色的位置开始，到旋转角色的位置结束。我们将观察所使用路径查找算法的一个关键细节。首先，将旋转角色拖到世界中一个位置，该位置与角色之间没有障碍物。

![](img/a1b5599f48baeb859393ce93e4e978a5_453_0.png)

### 图 12.4：无障碍物的路径

您会注意到路径包含的点相对较少（如上图所示，只有两个）。这是因为在没有任何障碍物的情况下，从一个位置找到另一个位置的路径相对简单，两个点足以表示该路径。现在，在角色的起始位置和旋转角色的位置之间拖入一个对象。

![](img/a1b5599f48baeb859393ce93e4e978a5_454_0.png)

### 图 12.5：路径中有障碍物

您现在会看到路径包含更多点，并且这些点绕过障碍物形成一条路径。这正是路径查找算法如此有价值的原因。由 AI 驱动的角色可以追逐目标，并显得足够智能，能够绕过障碍物，而不是简单地试图直线穿过它们。

现在我们对路径查找算法能为我们做什么有了一些了解，是时候学习如何创建人工智能角色了！我们首先必须包含 AI 模块，以便我们可以访问虚幻引擎中的 AI 函数。

## 包含 AI 模块

在 FirstGame.Build.cs 中，将“AIModule”添加到 PublicDependencyModuleNames。它应该如下所示：

```cpp
PublicDependencyModuleNames.AddRange(new string[] { "Core",
"CoreUObject", "Engine", "InputCore", "HeadMountedDisplay",
"UMG", "NavigationSystem", "AIModule" });
```

现在我们将触手可及地拥有 AI 功能。让我们来看看构成虚幻引擎 AI 系统的不同组件。

## 虚幻引擎 AI 的不同组件

虚幻引擎 AI 涉及多个不同的组件。这些组件共同构建出功能性 AI。在这里，我们对不同元素进行高层次概述。

- **AI 角色**：AI 角色只是从 Character 类派生的角色，就像我们的 MainCharacter 类一样。AI 角色的区别在于，它们使用 **AAIController** 作为其 Controller 类。
- **AI 控制器**：AIController 类与 Controller 类相似，因为它处理角色的移动。但是，AI 控制器具有专门为 AI 角色设计的附加功能，例如在给定导航路径的情况下使角色移动到目标。
- **行为树**：一个 **行为树** 是一种特殊的节点系统，用于确定 AI 角色的行为。它不同于我们习惯添加到 **事件图** 中的蓝图节点。行为树由专门用于控制 AI 角色的 AI 特定节点组成。
- **黑板**：黑板允许 AI 系统中的所有元素访问变量。可以把它想象成一块实际的黑板，上面列出了与 AI 角色相关的所有相关变量，系统中的任何元素都可以查看并可能更改黑板上变量的值。
- 导航网格：如前所述，导航网格确定路径查找算法可以在关卡中的哪些区域工作。在导航网格区域之外，AI 无法正常工作。

这些元素共同构成了虚幻引擎中的 AI 系统。我们将把这些功能结合起来创建功能性 AI。接下来，我们将深入探讨 AIController 类。

## AI 角色类

我们需要创建自己的 AI 角色类，以便在游戏中拥有 AI 控制的角色。基于 Character 类创建一个新类并将其命名为 Enemy。在构造函数声明下方添加以下内容：

```cpp
UPROPERTY(EditAnywhere, Category = "Pawn")
class UBehaviorTree* BehaviorTree;
```

现在我们有了一个用于在 Enemy 类中存储行为树的变量。编译您的代码。

接下来，在虚幻引擎编辑器中，在内容浏览器的 Content 下方，创建一个名为 Chapter12 的新文件夹。基于 Enemy 创建一个名为 Enemy_BP 的蓝图，并将其放置在此新文件夹中。双击它以打开它。

## 选择网格并使用 Countess AnimBP

Countess 角色附带了多个不同版本的骨骼网格，它们都使用相同的骨骼资产。这意味着我们可以为 Enemy 类重用动画蓝图。在组件面板中，选择 Mesh，并在详细信息面板中，将骨骼网格设置为 SM_Countess_Carnivale。将网格逆时针旋转 90 度，并在 Z 方向向下移动 80 个单位。在动画部分下，将动画模式设置为使用动画蓝图，并为动画类选择 MainAnim_BP。

![](img/a1b5599f48baeb859393ce93e4e978a5_457_0.png)

### 图 12.6：为 Enemy 添加网格

接下来，我们将为 Enemy 角色创建 AI 控制器。

## AI 控制器类

AIController 与 PlayerController 类相似。它处理其要控制的控制体的控制。但是，它包含专为 AI 设计的附加函数。例如，它具有移动到世界中特定位置或角色的能力。它还有一个用于存储对黑板引用的变量。出于这些原因，我们将使用 AIController。

## 创建 AIController

我们现在将创建一个 AIController 类。

- 1. 基于 AIController 创建一个新类。您需要在虚幻引擎类创建向导的右上角勾选“显示所有类”。

![](img/a1b5599f48baeb859393ce93e4e978a5_458_0.png)

### 图 12.7：基于 AIController 创建类

- 2. 将此类命名为 EnemyController。
- 3. 在 EnemyController.h 的 GENERATED_BODY() 下方添加：

```cpp
public:
AEnemyController();
virtual void OnPossess(APawn* InPawn) override;
UBlackboardComponent* GetBlackboard();

protected:
UPROPERTY(BlueprintReadWrite, Category = Behavior)
class UBlackboardComponent* BlackboardComponent;
UPROPERTY(BlueprintReadWrite, Category = Behavior)
class UBehaviorTreeComponent* BehaviorTreeComponent;
```

我们将重写 OnPossess 函数，当控制器控制其分配的控制体时会调用该函数。我们还创建了一个受保护部分，在其中声明两个变量。第一个是名为 BlackboardComponent 的 UBlackboardComponent* 类型，用于存储名为 Enemy 的黑板组件。第二个是名为 BehaviorTreeComponent 的 UBehaviorTreeComponent* 类型，用于存储行为树组件。我们对两者都标记了 UPROPERTY，并将两者都设为 BlueprintReadWrite，以便我们可以从蓝图中访问和设置它们的值。我们还在公共部分为 BlackboardComponent 创建了一个 getter，以便我们可以轻松访问它。

- 4. 现在，在 EnemyController.cpp 的构造函数中，添加以下内容：

```cpp
BlackboardComponent =
CreateDefaultSubobject<UBlackboardComponent>
(TEXT("BlackboardComp"));
check(BlackboardComponent);
```

```cpp
BehaviorTreeComponent =
CreateDefaultSubobject<UBehaviorTreeComponent>
(TEXT("BehaviorTreeComp"));
check(BehaviorTreeComponent);
```

在这里，我们使用 CreateDefaultSubobject 来创建 UBlackboardComponent 和 UBehaviorTreeComponent。我们还使用 check 宏来确保它们有效，如果无效则导致执行停止。

- 5. 现在，在 EnemyController.cpp 中，提供重写函数 OnPossess 的定义：

```cpp
void AEnemyController::OnPossess(APawn* InPawn)
{
Super::OnPossess(InPawn);
if (InPawn == nullptr)
{
return;
}
AEnemy* Enemy = Cast<AEnemy>(InPawn);
if (Enemy)

