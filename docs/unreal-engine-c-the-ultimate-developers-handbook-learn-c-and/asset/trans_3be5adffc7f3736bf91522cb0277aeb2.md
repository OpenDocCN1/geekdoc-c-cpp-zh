

void Activate();

我们将此函数设为蓝图原生事件、蓝图可调用，并将其类别设为 Interfaces。

现在我们将为会响应 Floor Switch 的物品创建一个类。基于 Actor 创建一个名为 SwitchTarget 的新 C++ 类。

## 继承自 Switch 接口

在 SwitchTarget.h 中，我们首先需要做的是继承自 SwitchInterface 类。

- 1. 在声明 ASwitchTarget 类的行中添加以下内容：

```
class FIRSTGAME_API ASwitchTarget : public AActor, public ISwitchInterface
```

现在我们可以向 SwitchTarget 类添加一些变量。

- 2. 在构造函数声明下方，我们将添加以下内容：

```
UPROPERTY(VisibleAnywhere)
class UStaticMeshComponent* TargetMesh;

FVector InitialLocation;

FRotator InitialRotation;
```

我们为 Switch Target 的可视化表示声明了一个名为 TargetMesh 的静态网格组件。然后，我们有一个 FVector 和一个 FRotator，分别用于初始位置和旋转，分别名为 InitialLocation 和 InitialRotation。

- 3. 在 Tick 函数声明下方，添加：

```
virtual void Activate_Implementation() override;

UFUNCTION(BlueprintImplementableEvent, Category = "Switch Target")
void ActivateSwitchTarget();

UFUNCTION(BlueprintCallable, Category = "Floor Switch")
void UpdateSwitchLocation(float Location, float Rotation);
```

首先，我们声明从 ISwitchInterface 类继承的 Activate 函数。由于这是一个蓝图原生事件，我们必须在名称后附加 _Implementation。该函数是 virtual 和 override，因此我们将其标记为如此。接下来，我们将创建蓝图可实现事件 ActivateSwitchTarget，以便我们可以在 C++ 中调用函数并在蓝图中触发操作。我们还拥有 UpdateFloorSwitchLocation，它接受一个名为 Location 的 float，该值将被传入以移动 Switch Target 的位置。它还接受一个名为 Rotation 的 float，该值将被传入以更改 Switch Target 的旋转。现在我们可以处理 SwitchTarget.cpp 中的上述代码。

- 4. 在构造函数中，添加：

```
TargetMesh =
CreateDefaultSubobject<UStaticMeshComponent>
(TEXT("TargetMesh"));
RootComponent = Cast<USceneComponent>(TargetMesh);
```

我们使用 CreateDefaultSubobject 来构造 TargetMesh 变量。将其强制转换为 USceneComponent 后，我们将 RootComponent 设置为它。现在，对 TargetMesh 的任何更改都会影响整个 Actor。

- 5. 接下来，在 BeginPlay 中添加以下内容：

```
InitialLocation = GetActorLocation();
InitialRotation = GetActorRotation();
```

- 6. 最后，定义 UpdateFloorSwitchLocation：

```
void ASwitchTarget::UpdateSwitchLocation(float Location, float Rotation)
{
FVector NewLocation = InitialLocation;
NewLocation.Z += Location;
TargetMesh->SetWorldLocation(NewLocation);
FRotator NewRotation = InitialRotation;
NewRotation.Yaw += Rotation;
TargetMesh->SetWorldRotation(NewRotation);
}
```

我们使用与 FloorSwitch 类类似的技术，只不过我们还会更新网格的旋转。

- 7. 我们还将添加以下实现：

```
void ASwitchTarget::Activate_Implementation()
{
ActivateSwitchTarget();
}
```

当接口函数 Activate 被调用时，我们将简单地调用 ActivateSwitchTarget，我们将稍后在蓝图中定义它。

- 8. 在 SwitchTarget.cpp 的顶部添加以下内容：

```
#include "Components/StaticMeshComponent.h"
```

- 9. 为了在 SwitchTarget.h 文件中定义 Switch 接口，添加：

```
#include "SwitchInterface.h"
```

请记住，以下行必须是最后一个 include：

```
#include "SwitchTarget.generated.h"
```

所以请确保所有其他 include 都在它之上。

- 10. 基于 SwitchTarget 创建一个名为 SwitchTarget_BP 的蓝图，并将其放置在 Chapter11 文件夹中。选择 TargetMesh 组件，并为静态网格选择 Shape_Cube。

- 11. 接下来，在事件图中，添加一个“事件 激活 Switch Target”节点。这是我们在 C++ 中声明的蓝图可实现事件。从其输出引脚，创建一个时间线并将其命名为 SwitchTargetTimeline。双击它以打开，并添加一个名为 Location Track 的浮点轨道。添加另一个名为 Rotation Track 的浮点轨道。在 Location Track 中，分别添加两个点，位于 (0.0, 0.0) 和 (1.5, -200.0)。在 Rotation Track 中，分别添加两个点，位于 (0.0, 0.0) 和 (1.5, 360.0)。在 Location Track 中，选择两个点，右键单击并选择 Auto 以创建平滑曲线。在 Rotation Track 中执行相同操作。有关创建时间线的更多信息，请参阅第 9 章 – 游戏机制。

- 12. 回到事件图中，添加对“更新 Switch 位置”的调用。

这是我们在 C++ 中定义的用于更新网格旋转和位置的蓝图可调用函数。将时间线的 Location Track 和 Rotation Track 浮点输出连接到此函数调用的输入。确保所有执行线都按如下图所示连接。

![](img/a1b5599f48baeb859393ce93e4e978a5_443_0.png)

图 11.10：在蓝图中激活时间线

现在我们必须想出如何实际调用接口函数。我们将从 FloorSwitch 类中执行此操作。

- 13. 在 FloorSwitch.h 中，在 class AMainPlayerController* MainPlayerController; 下方添加以下内容：

```
UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Switch")
TArray<class ASwitchTarget*> SwitchTargets;

UFUNCTION(BlueprintCallable)
void ActivateSwitchTargets();
```

我们创建了一个指向 AActor 类的指针的 TArray。我们将其设为 EditAnywhere，以便我们可以从详细信息面板中向其中添加元素。我们将其设为 BlueprintReadOnly，以防我们想要从蓝图访问它，但不希望从蓝图中设置它。我们声明了一个蓝图可调用函数 ActivateSwitchTargets，我们希望使用它来遍历 SwitchTargets 数组。

- 14. 在 FloorSwitch.cpp 中按如下定义它：

```
void AFloorSwitch::ActivateSwitchTargets()
{
    for (ASwitchTarget* SwitchTarget : SwitchTargets)
    {
        ISwitchInterface* Interface = Cast<ISwitchInterface>
        (SwitchTarget);
        if (Interface)
        {
            SwitchTarget->Activate_Implementation();
        }
    }
}
```

我们遍历 SwitchTargets 中的每个项目。然后，我们创建一个类型为 ISwitchInterface* 的局部变量，并用强制转换为此类型的结果填充它。如果成功，我们将使用 SwitchTarget 来调用 Activate_Implementation 函数。重要的是，我们要从 SwitchTarget 变量而不是 Interface 变量调用接口函数，因为从 Interface 对象中，该函数未定义。这将导致调用 Activate_Implementation 函数，它是一个蓝图原生事件。将调用该函数，其中我们调用了 ActivateSwitchTarget()，这是一个蓝图可实现事件，会导致在蓝图中启动时间线。

- 15. 确保 FloorSwitch.cpp 中包含以下内容：

```
#include "SwitchInterface.h"
#include "SwitchTarget.h"
```

剩下的唯一事情是确保 TArray SwitchTargets 中有项目。

- 16. 回到 Unreal Engine 编辑器，在 FloorSwitch_BP 旁边放置几个 SwitchTarget_BP 实例。

![](img/a1b5599f48baeb859393ce93e4e978a5_445_0.png)

图 11.11：在 FloorSwitch 附近放置 Switch Targets

- 17. 现在，选择 FloorSwitch 实例，在详细信息面板中搜索“switch targets”并注意 Switch Targets 数组：

![](img/a1b5599f48baeb859393ce93e4e978a5_445_1.png)

图 11.12：Switch Targets 数组

- 18. 通过单击 0 个数组元素旁边的 + 图标手动向此数组添加元素。在新元素上，我们可以选择吸管工具，这将允许我们从视口中的关卡内选择一个对象。

