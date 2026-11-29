

- 1. 在 `Enemy.h` 中，添加以下内容：

```
UPROPERTY(VisibleAnywhere, Category = "BehaviorTree")
class USphereComponent* AgroSphere;
```

```
UPROPERTY(VisibleAnywhere, Category = "BehaviorTree")
USphereComponent* AttackSphere;
```

```
UFUNCTION()
void AgroSphereBeginOverlap(UPrimitiveComponent*
OverlappedComponent, AActor* OtherActor, UPrimitiveComponent*
OtherComp, int32 OtherBodyIndex, bool bFromSweep, const
FHitResult & SweepResult);
```

```
UFUNCTION()
void AgroSphereEndOverlap(UPrimitiveComponent*
OverlappedComponent, AActor* OtherActor, UPrimitiveComponent*
OtherComp, int32 OtherBodyIndex);
```

```
UFUNCTION()
void AttackSphereBeginOverlap(UPrimitiveComponent*
OverlappedComponent, AActor* OtherActor, UPrimitiveComponent*
OtherComp, int32 OtherBodyIndex, bool bFromSweep, const
FHitResult & SweepResult);
```

```
UFUNCTION()
void AttackSphereEndOverlap(UPrimitiveComponent*
OverlappedComponent, AActor* OtherActor, UPrimitiveComponent*
OtherComp, int32 OtherBodyIndex);
```

首先，我们前向声明一个名为 AgroSphere 的 USphereComponent。我们使用 VisibleAnywhere 标记此 UPROPERTY，并为其指定 Category "BehaviorTree"。接下来，我们声明一个名为 AttackSphere 的 USphereComponent。我们不需要再次前向声明它，因为 USphereComponent 已在此文件中前向声明过。我们为其赋予与 AgroSphere 相同的 UPROPERTY 设置。由于我们将为这些球体添加重叠事件，因此我们声明 AgroSphereBeginOverlap 和 AgroSphereEndOverlap，使用适当的输入参数签名，该签名可在声明这些内容的 PrimitiveComponent.h 中查看。我们还使用相同的输入参数签名声明 AttackSphereBeginOverlap 和 AttackSphereEndOverlap。

- 2. 我们将在构造函数中创建这些内容：

```
AgroSphere = CreateDefaultSubobject<USphereComponent>
(TEXT("AgroSphere"));
AgroSphere->SetupAttachment(GetRootComponent());
```

```
AttackSphere = CreateDefaultSubobject<USphereComponent>
(TEXT("AttackSphere"));
AttackSphere->SetupAttachment(GetRootComponent());
```

- 3. 我们的下一步是定义重叠函数。

- 4. 在 Enemy.cpp 中，添加：

```
void AEnemy::AgroSphereBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
    if (OtherActor)
    {
        AMainCharacter* Main = Cast<AMainCharacter>(OtherActor);
        if (Main)
        {
            if (EnemyController == nullptr)
            {
                EnemyController = Cast<AEnemyController>(GetController());
            }
            EnemyController->GetBlackboard()
            ->SetValueAsObject(TEXT("TargetActor"), Main);
        }
    }
}
```

- 5. 并添加以下包含：

```
#include "MainCharacter.h"
```

在 AgroSphereBeginOverlap 中，我们首先检查 OtherActor 以确保它不是 null。然后，我们将 OtherActor 转换为 AMainCharacter，创建一个名为 Main 的 AMainCharacter* 类型局部变量，并将此值存储在其中。我们检查此变量，然后检查我们的 EnemyController 变量也不是 null。如果是，我们调用 GetController，将其返回值转换为 AEnemyController，并将其存储在 EnemyController 中。最后，既然我们知道已与主角重叠并且拥有有效的 EnemyController，我们就调用 EnemyController 的 SetValueAsObject 函数。这会为对象黑板键设置一个黑板键值。我们必须传入键的名称，由于我们黑板中的对象键名为 TargetActor，因此我们提供此名称。第二个参数是值，为此我们使用 Main。

- 6. 让我们定义 AgroSphereBeginOverlap：

```
void AEnemy::AgroSphereBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
    if (OtherActor)
    {
        AMainCharacter* Main = Cast<AMainCharacter>(OtherActor);
        if (Main)
        {
            if (EnemyController == nullptr)
            {
                EnemyController = Cast<AEnemyController>(GetController());
            }
            EnemyController->GetBlackboard()->SetValueAsObject(TEXT("TargetActor"), Main);
        }
    }
}
```

我们首先检查 OtherActor。如果不为 null，我们将其转换为 AMainCharacter 并将其存储在局部变量 Main 中。如果 EnemyController 为 null，我们使用 GetController 获取它，将其转换为 AEnemyController，然后将其存储在我们的变量 EnemyController 中。此检查之后，我们在 EnemyController 上调用 GetBlackboard。接着我们调用 SetValueAsObject。这会设置一个黑板键值，首先传入键的名称，然后传入要设置的值。我们将 TargetActor 黑板键设置为 Main 中存储的值。这样，每当 AgroSphere 被重叠时，如果与其重叠的对象是主角，黑板键 TargetActor 将保存对主角的引用。

- 7. 定义 AgroSphereEndOverlap。AgroSphereEndOverlap 的代码与 AgroSphereBeginOverlap 中的代码相同，只有一处不同：不再为 SetValueAsObject 的第二个参数传递 Main，而是传递 nullptr。这样，当角色停止与 AgroSphere 重叠时，黑板键值将为 null。

- 8. 定义 AttackSphereOverlapBegin 和 AttackSphereOverlapEnd。AttackSphereOverlapBegin 和 AttackSphereOverlapEnd 的函数体将与 AgroSphere 的 AgroSphereBeginOverlap 和 AgroSphereEndOverlap 具有相同的代码，除了设置黑板键的那一行。对于 AttackSphereOverlapBegin，该行是：

```
EnemyController->GetBlackboard()->SetValueAsBool(TEXT("InAttackRange"), true);
```

对于 AttackSphereOverlapEnd，该行是：

```
EnemyController->GetBlackboard()->SetValueAsBool(TEXT("InAttackRange"), false);
```

- 9. 最后，我们需要将重叠函数绑定到球体组件上的委托。在 BeginPlay 中，添加以下内容：

```
AgroSphere->OnComponentBeginOverlap.AddDynamic(this,
&AEnemy::AgroSphereBeginOverlap);
AgroSphere->OnComponentEndOverlap.AddDynamic(this,
&AEnemy::AgroSphereEndOverlap);
AttackSphere->OnComponentBeginOverlap.AddDynamic(this,
&AEnemy::AttackSphereBeginOverlap);
AttackSphere->OnComponentEndOverlap.AddDynamic(this,
&AEnemy::AttackSphereEndOverlap);
```

- 10. 我们必须添加包含：

```
#include "Components/SphereComponent.h"
```

现在，当主角与 AttackSphere 重叠时，InAttackRange 布尔型黑板键值将设置为 true，当主角停止与其重叠时，InAttackRange 将设置为 true。这将使我们能够确定 AI 角色攻击的合适时机。

- 11. 在 Enemy_BP 蓝图中，将 AgroSphere 半径设置为 600.0，将 AttackSphere 半径设置为 90.0。这些值可以在蓝图中调整，但目前这些值是合适的。

我们现在有两个重叠球体：AgroSphere 和 AttackSphere。当主角走进 AgroSphere 时，AI 角色将其黑板键 TargetActor 设置为主角，当主角走出该球体时，TargetActor 键将被清除为 null。当主角走得更近并进入 AttackSphere 时，InAttackRange 黑板键将设置为 true（请记住，此键是布尔类型）。既然我们正在设置黑板键，是时候实际使用它们了。让我们编程让 AI 在角色靠近时追击该角色。

## 添加追击行为

现在我们准备在行为树中实现追击行为。

在行为树图中，按住 _ALT_ 并左键单击 _Sequence_ 节点顶部的栏，以断开连接到 _Root Node_ 的分支。突出显示 Sequence 节点及其连接的所有节点，并将它们拖到右侧。

![](img/a1b5599f48baeb859393ce93e4e978a5_485_0.png)

**图 12.29: 分离序列节点并将其移至右侧**

现在，从 _Root_ 节点拖出底部栏并选择 _Selector_ 以创建一个 _Selector_ 节点。请记住，_Selector_ 节点将从左到右执行其子分支，直到其中一个成功。一旦成功，它将向其父节点报告成功。从 selector 拖出到左侧并创建另一个 _Selector_ 节点。从第一个（顶部）Selector 拖出并将其连接到 _Sequence_ 节点。

