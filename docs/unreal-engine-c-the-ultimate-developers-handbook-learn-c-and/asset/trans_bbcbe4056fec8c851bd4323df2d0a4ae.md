
SwordCollisionBox->SetupAttachment(GetMesh(),
FName("WeaponLSocket"));

SwordCollisionBox->SetCollisionEnabled(ECollisionEnabled::NoCollision);
SwordCollisionBox->SetCollisionObjectType(ECollisionChannel::ECC_WorldDynamic);
SwordCollisionBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Ignore);
SwordCollisionBox->SetCollisionResponseToChannel(ECollisionChannel::ECC_Pawn,
ECollisionResponse::ECR_Overlap);

我们将使用以下包含文件：

```
#include "Components/BoxComponent.h"
#include "Animation/AnimInstance.h"
#include "Components/CapsuleComponent.h"
```

我们创建 SwordCollisionBox 并调用 SetupAttachment，就像我们对待之前的组件一样。不过，这次我们使用一个接受两个参数的 SetupAttachment 重载版本。对于第一个参数，我们通过传入 GetMesh() 来选择要将此碰撞盒附加到的网格组件。第二个参数是要附加盒子的可选插槽。这必须是一个 FName，因此我们使用 FName 宏将字符串字面量“WeaponLSocket”转换为 FName。

- 14. 打开 Unreal Engine，在内容浏览器中，进入 Content -> Chapter7 并打开 MainAnim_BP。在右上角，单击 Skeleton 图标。在 Skeleton Tree 面板中，向下滚动直到找到名为 weapon_l 的骨骼。左键单击它将其选中，然后选择 Add Socket。将出现一个名为 weapon_lSocket 的新插槽。左键单击它将其选中，然后右键单击它并选择 Rename Socket。将其重命名为 WeaponLSocket。再次左键单击 weapon_l 骨骼并添加另一个插槽。将此插槽命名为 WeaponBladeLSocket 并进入 Translation Mode（单击默认出现的旋转小部件并按 W，或单击 Viewport 右上角的平移图标）。将插槽沿刀刃向上拖动大约三分之二的位置，如下图所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_506_0.png)

### 图 12.37：将 WeaponBladeLSocket 沿刀刃向上拖动

现在我们有一个用于附加盒子的插槽，以及在刀刃上放置的另一个插槽。我们将很快使用此插槽作为生成命中粒子的位置。由于角色和敌人共享同一个骨骼，我们只需执行一次此操作。

- 15. 现在我们将在 BaseCharacter.cpp 中定义上述函数。

首先，添加：

```
void ABaseCharacter::ActivateCollision()
{
    SwordCollisionBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
}
```

```
void ABaseCharacter::DeactivateCollision()
{
    SwordCollisionBox->SetCollisionEnabled(ECollisionEnabled::NoCollision);
}
}

这些函数仅将 Box Collision 的 Collision Enabled 属性设置为 QueryOnly（当应激活碰撞时）或 NoCollision（当应禁用碰撞时）。

- 16. 接下来，添加：

```
float ABaseCharacter::TakeDamage(float DamageAmount, struct FDamageEvent const & DamageEvent, class AController * EventInstigator, AActor * DamageCauser)
{
    if (Health - DamageAmount <= 0.f)
    {
        Health = 0.f;
        Die(DamageCauser);
    }
    else
    {
        Health -= DamageAmount;
    }

    return DamageAmount;
}
```

每次触发 Delegate 时，都会传递此函数的几个参数。

-   - float 类型的 DamageAmount 最为重要，因为它表示造成的伤害量。
-   - FDamageEvent 是一个结构体，包含与伤害事件相关的特定信息。
-   - EventInstigator 是造成伤害的 Pawn 的 Controller。
-   - DamageCauser 是造成伤害的 Actor。所有这些信息都可根据我们想要执行的操作来使用。在我们的情况中，我们只是从 Health 中减去 DamageAmount 以查看结果是否小于或等于零。如果是，我们将 Health 设置为 0.0，然后调用 Die。我们创建了带有 AActor* 类型输入参数的 Die，以便可以传入 DamageCauser。如果伤害量未使 Health 降至 0.0 或以下，我们只是从 Health 中减去 DamageAmount。此函数的返回类型为 float，因此我们只需返回 DamageAmount。

- 17. 接下来，我们定义：

```
void ABaseCharacter::SwordBoxBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
}
```

目前我们不需要向此函数体添加任何代码，因为我们将在子类中对其进行重写，并在那里赋予其功能。

- 18. 接下来，添加：

```
void ABaseCharacter::Die(AActor* Causer)
{
    UAnimInstance* AnimInstance = GetMesh()->GetAnimInstance();
    if (AnimInstance && CountessAttackMontage)
    {
        AnimInstance->Montage_Play(CountessAttackMontage, 1.0f);
        AnimInstance->Montage_JumpToSection(FName("Death"), CountessAttackMontage);
    }
    SwordCollisionBox->SetCollisionEnabled(ECollisionEnabled::NoCollision);
    GetCapsuleComponent()->SetCollisionEnabled(ECollisionEnabled::NoCollision);
    bAttacking = false;
}
```

对于 Die 函数，我们使用 GetMesh 访问骨骼网格，并调用 GetAnimInstance 来获取 Anim Instance。在确保它不为 null 且 CountessAttackMontage 也不为 null 之后，我们调用 Montage_Play，传入 CountessAttackMontage。我们将动画速度指定为 1.0。我们还跳转到死亡动画的蒙太奇部分。到目前为止，我们在 countess attack montage 中只有 Attack 蒙太奇部分。我们将很快添加一个 Death 部分。

接下来，我们将 SwordCollisionBox 和 CapsuleComponent 的 Collision Enabled 都设置为 NoCollision，因为角色将死亡，碰撞将不再合适。

我们将添加 Death 蒙太奇部分。

- 19. 在 Unreal Engine 中，打开 CountessAttack 蒙太奇（位于 Chapter9 文件夹中）。在屏幕右下角的 Asset Browser 中，搜索 Death 动画。将此动画拖动到 Montage 部分顶部的灰色带上。在带上右键单击并选择 New Montage Section。将此部分命名为 Death。确保标记部分开始的绿色垂直线位于 Death 动画的开头（由带上的绿色部分表示），如下图所示。

![](img/a1b5599f48baeb859393ce93e4e978a5_509_0.png)

### 图 12.38：Countess Attack 蒙太奇中的动画部分

现在我们的蒙太奇有两个部分。检查 Sections 部分，并确保每个 Preview 条上只有一个动画。如果每个 Preview 条上有多个动画，可以单击其中一个部分旁边的绿色 x 图标。这可确保每个部分只播放一个动画。

![](img/a1b5599f48baeb859393ce93e4e978a5_510_0.png)

### 图 12.39：Sections 部分

接下来，我们将在 Notifies 部分添加 Anim Notifies。灰色的 Notifies 条右侧有一个 + 图标。单击它以添加第二个条。这使我们有更多空间进行操作。在条的开头，在 Attack 部分中，右键单击并创建一个名为 EnableCollision 的新 notify。添加另一个名为 DisableCollision 的 notify。使用 Figure 12.40 中屏幕底部看到的红色滑块来浏览动画并找到放置这些 notify 的正确位置。EnableCollision 应该在剑击之前，DisableCollision 应该在剑击之后。

![](img/a1b5599f48baeb859393ce93e4e978a5_510_1.png)

### 图 12.40：添加 Anim Notifies

如上图所示，在条的末尾（在 Death 部分中）添加另一个名为 DeathEnd 的 Anim Notify。

- 20. 现在我们的蒙太奇已设置为调用我们的 anim notifies。转到 Animation Blueprint 中的 Event Graph 并添加以下节点：

![](img/a1b5599f48baeb859393ce93e4e978a5_511_0.png)

### 图 12.41：为 Anim Notifies 添加节点

我们将 Pawn 转换为 BaseCharacter，以便可以调用我们创建的 anim notifies 对应的 BlueprintCallable 函数 ActivateCollision、DeactivateCollision 和 DeathEnd。由于 MainCharacter 和 Enemy 类都继承了这些函数，因此无论 Animation Blueprint 属于哪个子类，都会调用它们。

我们还可以更改 AttackEnd notify 的实现。由于 Enemy 和 角色 现在都从 BaseCharacter 继承了 SetIsAttacking，我们可以简单地将 Pawn 转换为 BaseCharacter 并直接调用该函数，如下所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_511_1.png)
