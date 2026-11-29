

这些将具有我们在 CountessSaveGame 构造函数中设置的默认值。

并且我们必须在 MainCharacter.cpp 的顶部包含以下内容：

```
#include "CountessSaveGame.h"
#include "Kismet/GameplayStatics.h"
```

现在我们有一个保存函数了。对于加载，按如下方式定义 LoadGame：

```
void AMainCharacter::LoadGame()
{
    UCountessSaveGame* LoadGameInstance =
    Cast<UCountessSaveGame>
    (UGameplayStatics::CreateSaveGameObject(UCountessSaveGame::StaticClass()));

    LoadGameInstance = Cast<UCountessSaveGame>
    (UGameplayStatics::LoadGameFromSlot(LoadGameInstance->PlayerName, LoadGameInstance->UserSlot));

    Health = LoadGameInstance->Health;
    MaxHealth = LoadGameInstance->MaxHealth;

    SetActorLocation(LoadGameInstance->WorldLocation);
    SetActorRotation(LoadGameInstance->WorldRotation);
}
```

我们使用 CreateSaveGameObject 创建一个 UCountessSaveGame 对象，并再次传入 UCountessSaveGame::StaticClass 返回的值。我们将其转换为 UCountessSaveGame 并将其存储在局部变量 LoadGameInstance 中。

接下来，我们使用 UGameplayStatics::LoadGameFromSlot 来加载游戏。此函数接受一个用于名称的 FString 和一个用于插槽的 uint32。由于我们将使用 UCountessSaveGame 类中这些变量的默认值来保存游戏，因此我们将传入这些值。此函数返回 USaveGame 类型，因此我们将其转换为 UCountessSaveGame 并将其存储回 LoadGameInstance 变量中，覆盖其先前的值。现在我们可以访问此对象上的变量，这些变量将包含在保存游戏时写入其中的保存值。如果我们尚未保存游戏，它们将简单地包含默认值。我们访问 Health 和 MaxHealth 并将这些设置在角色上。我们还访问 WorldLocation 和 WorldRotation 并使用 SetWorldLocation 和 SetWorldRotation 为角色设置这些值。

现在，剩下的就是实际调用这些函数。由于我们将这些设置为 BlueprintCallable，我们可以从我们的 PauseMenu 蓝图小部件中调用它们。我们现在将这样做。

## 从暂停菜单调用保存和加载函数

现在，在 PauseMenu 蓝图小部件中，单击 SaveGame 按钮，在 Details 面板中向下滚动到底部，在 Events 部分中，单击 On Clicked 旁边的 + 按钮。这将为 SaveGame 按钮创建一个事件。对 LoadGame 按钮执行相同操作。在 Event Graph 中，您将拥有事件 On Clicked (SaveGameButton) 和 On Clicked (LoadGameButton)。添加以下蓝图逻辑：

![](img/a1b5599f48baeb859393ce93e4e978a5_392_0.png)

图 9.78：保存和加载的蓝图逻辑

我们使用 Get Player Pawn 获取玩家 pawn，然后将其转换为 MainCharacter_BP。从那里，我们调用我们的 BlueprintCallable 函数 SaveGame 和 LoadGame。现在，当我们单击 SaveGame 和 LoadGame 按钮时，Health、MaxHealth、WorldLocation 和 WorldRotation 值将分别被保存和加载。

现在按下 Play 并测试！在世界中跑到一个位置，注意健康条数值，然后按 Q 打开暂停菜单。单击 Save Game。现在跑到另一个位置，撞击一个 Hazard 或健康拾取物以更改 Health 值，然后按 Q 打开暂停菜单，并按 Load Game。角色应该返回到保存的位置和旋转，健康条应该返回到其保存的值！

## 摘要

本章我们涵盖了大量内容。首先，我们学习了如何创建 Anim Montages 并调用 Montage_Play 函数在动画蓝图之外播放动画。我们学习了如何混合动画，以便角色可以从腰部向下继续奔跑，并从腰部向上播放攻击动画。

我们了解了 Anim Notifies，它们会在动画的特定点被触发时创建事件。我们还学习了如何创建健康拾取物和危险物——这些是以积极或消极方式影响角色健康的游戏机制。这也使我们作为开发人员能够创建任何我们想要的拾取物类型，因为我们知道如何使用 Overlap Events，并可以使用 Destroy 函数在拾取对象后删除它们。

然后，我们学习了如何创建地板开关和门。我们创建了一个 FloorSwitch 类，它既包含一个阻挡开关，也包含一个升降门，并且我们使用了 Timeline 节点来根据时间轨道上的平滑曲线随时间改变它们的高程值。

我们还创建了一个 Blueprint 原生事件，它在 C++ 中有部分实现，在蓝图中有部分实现。我们学习了如何在蓝图中添加对其父版本的调用，以确保函数的 C++ 部分将运行。

我们创建了一个暂停菜单，并学习了如何暂停游戏并冻结控件，以便玩家在游戏暂停时只能影响 HUD 元素。我们在暂停菜单的 Widget Blueprint 上创建了按钮，并将这些按钮绑定到事件。我们学习了如何退出和恢复游戏。

最后，我们学习了如何创建 SaveGame 对象以保存信息并将其加载回来，我们在 BlueprintCallable 函数中完成了此操作，并分别将其绑定到暂停菜单中的 SaveGame 和 LoadGame 按钮。

我们现在拥有一个具有大多数视频游戏中常见的许多必要功能的可运行游戏！我们现在准备好继续学习游戏开发者的工具了。

在下一章中，我们将了解更多关于日志记录、调试以及一个有趣且重要的主题：追踪——即向某个方向发射一条不可见的线并检测是否击中了某物，从而引发 Hit Event，然后可选择以某种方式使用该 Hit Event 的结果。我们正在取得巨大进展！

## 第 10 章 – 日志记录、调试工具和追踪

日志记录、调试工具和追踪是游戏开发者在开发游戏时可以使用的工具，以确保他们的代码按预期运行。能够在特定时间或执行某些函数时将消息打印到输出日志或屏幕上可能非常宝贵。将调试形状绘制到屏幕上也可以提供额外信息。追踪是一种涉及发射射线或形状并检测对象是否被击中的技术，通常会提供有关碰撞的信息，例如位置、被击中的对象、击中表面的法线向量等。本章将涵盖的主题包括：

- UE_LOG 和详细级别：我们已经知道如何记录警告消息，但还有其他类型的消息和详细级别，允许您启用或关闭某些类型的日志消息。
- 打印调试消息和创建调试宏：在运行时将消息记录到屏幕上可能非常有用。将宏用作这些函数的简写可以在需要使用这些功能时加快开发时间。
- 绘制调试形状：能够在屏幕上的某个位置绘制形状可极大地帮助可视化世界中某些操作发生的时间和位置。
- 执行射线追踪：能够发射激光束并提取有关对象是否被击中的信息对开发者来说是一个非常有用的工具。我们将学习如何执行此操作。
- 各种形状的追踪：直线追踪并非我们能进行的唯一类型。可以追踪其他形状，并且有针对不同形状的不同使用场景。我们将在本节中讨论它们。

我们现在将深入探讨 UE_LOG 的功能并解释详细级别。

### 使用 UE_LOG 和详细级别

正如我们所见，将消息发送到 **输出日志** 可用于确保函数正在被调用。我们还看到可以将信息记录到 **输出日志**，向我们展示代码正在处理的数据。我们尚未看到的是，记录到 **输出日志** 的信息也会输出到日志文件中，该文件位于游戏文件夹的 **已保存 -> 日志** 中。如果您不知道计算机上游戏文件夹的位置，只需打开 **Epic Games 启动器**，在 **虚幻引擎 -> 库** 中，找到游戏项目的图标，右键单击，然后选择 **在文件夹中显示**。

![](img/a1b5599f48baeb859393ce93e4e978a5_396_0.png)

**图 10.1：查找项目的文件位置**

取决于游戏的开发阶段以及正在记录的信息的性质，您可能关心也可能不关心某些日志。出于这个原因，我们有 **详细级别** – 这些级别根据其详细设置控制打印哪些日志。

### 日志类型

让我们看看我们一直在使用的日志：

```
UE_LOG(LogTemp, Warning, TEXT("BeginOverlap"));
```

**UE_LOG** 宏将日志类型作为其第一个参数。此日志的日志类型称为 _LogTemp_。您可以在 **输出日志** 中看到它：

