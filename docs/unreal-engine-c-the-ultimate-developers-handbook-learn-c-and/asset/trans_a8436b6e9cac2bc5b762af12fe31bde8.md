

![](img/a1b5599f48baeb859393ce93e4e978a5_446_0.png)

图 11.13: 选择放置工具

19. 选中放置工具后，在关卡中左键单击其中一个开关目标对象。向数组添加另一个元素，并使用相同的方法选择另一个开关目标对象。

![](img/a1b5599f48baeb859393ce93e4e978a5_446_1.png)

图 11.14: 包含两个元素的数组

现在数组中有两个元素，我们的函数 ActivateSwitchTargets 将遍历其中的每一个。

现在代码已编译，按下 Play 并运过地板开关，观看开关目标下沉到地板并旋转！我们还可以向数组中添加任意数量的元素。此外，我们可以创建任意数量的类来实现 SwitchInterface。我们可以在其中为 Activate 函数创建自己独特的功能。如果类派生自 SwitchTarget，它可以添加到 FloorSwitch 的 Actor 数组中。创建新类、在其中实现 SwitchInterface 并将其添加到 FloorSwitch 实例的数组中，留给读者作为练习。

## 摘要

我们已看到，只要一个类持有另一个类的引用，类间通信就可以直接在类之间进行。我们还学习了委托及其如何涉及信息的发送方和接收方。我们了解到，使用委托时，接收方必须持有发送方的引用，才能将函数绑定到发送方的委托上。我们学习了涉及从一个类向另一个类发送消息的常规委托。接着我们了解到，动态委托可以保存在蓝图中。最后我们看到，多播委托可以向多个监听器广播。最后，我们了解到可以创建接口，并让 Actor 继承自接口，从而利用多重继承。我们看到，继承自接口的类可以实现其自身版本的接口函数，且信息的发送方必须持有接收方的引用才能调用这些函数。

现在我们已学习这些重要的通信技术，准备深入游戏开发中最激动人心的方面之一：人工智能！我们将深入探讨行为树及其如何在虚幻引擎中用于让 AI 变得有趣且引人入胜。很快，我们的关卡中就会有自己的 AI 控制的 Pawn 了！！

## 第 12 章 – AI 和行为树

**人工智能**在游戏中是决定 NPC（非玩家角色）在游戏中自行行为以及响应玩家动作的代码。本章专门用于创建人工智能 NPC，使您的游戏栩栩如生，并让您的角色有其他实体可以交互。本章将涵盖以下主题：

- 寻找 Actor 的路径：为了让 AI 角色能够移动到 Actor，它必须能够找到通往该 Actor 的路径。
- 包含 AI 模块：为了使用 AI 类，我们必须将 AI 模块添加到项目中，以便编译器能识别这些类型。
- 虚幻引擎 AI 的不同组件：虚幻引擎包含一套丰富的 AI 创建工具。我们将在此概述并解释每个工具的用途。
- AI 角色类：我们学习如何创建以 AI 功能为目标的角色类。
- AI 控制器类：我们学习 AIController 类及其与常规控制器类的区别。
- 行为树和不同节点：我们学习行为树及其如何通过使用特殊节点来创建 AI 逻辑。
- 创建可工作的行为树：我们为 AI 角色创建一个实际的行为树。
- 导航网格生成设置：我们解释导航网格的设置及如何调整它们。
- 导航链接代理：我们学习导航链接代理及其如何连接导航网格中的间隙。
- 导航修饰体积：我们学习如何添加修改导航网格的体积。
- 在运行时重建导航网格：我们学习如何设置导航网格在运行时重建，以适应游戏中的移动几何体。

在本章结束时，我们将创建一个可工作的 AI 非玩家角色。让我们开始吧！

## 寻找 Actor 的路径

虚幻引擎包含旨在使人工智能更容易的内置函数。最基本的 AI 功能之一是从一个位置找到通往另一个位置的路径。当你想到一个对象到另一个对象的路径是一条直线时，这可能看起来相对简单。然而，当两个对象之间存在障碍物时，从一个对象到另一个对象的直线行不通。需要有一种方法让路径绕过障碍物（否则路径会直接穿过障碍物）。旨在解决此问题的算法称为**路径查找算法**，在计算机科学中已被充分理解。虚幻引擎内置了路径查找功能，对于游戏开发者来说，从一个对象找到另一个对象的路径，只需理解如何使用这些函数即可。

## 添加导航网格边界体积

为了使路径查找在虚幻引擎中工作，必须添加一个**导航网格**——放置在关卡中的体积，用于指定 AI 导航区域。

- 1. 通过 **模式** 面板搜索“nav”并拖入一个 **导航网格边界体积**，将其添加到关卡中。

![](img/a1b5599f48baeb859393ce93e4e978a5_450_0.png)

图 12.1: 在模式中搜索导航网格边界体积

- 2. 拖入导航网格边界体积后，按键盘上的 P 键以激活体积的可视化模式。您将在导航网格框中看到绿色区域。

![](img/a1b5599f48baeb859393ce93e4e978a5_450_1.png)

图 12.2: 可视化导航网格

- 3. 接下来，缩放导航网格，使其覆盖关卡的整个地板。

如果绿色区域导致难以看到世界中的对象，只需再次按 P 键即可切换开关。您将看到世界中的对象在导航网格中创建孔洞，这实际上使它们成为路径查找算法需要绕过的障碍物。

![](img/a1b5599f48baeb859393ce93e4e978a5_451_0.png)

图 12.3: 在导航网格中创建孔洞的对象

现在我们的地图已有导航网格，准备好看到虚幻引擎的路径查找算法在行动了。首先，我们需要将“NavigationSystem”添加到 FirstGame.Build.cs 的 PublicDependencyModuleNames 中，以便使导航系统代码对我们的项目可用。

- 4. 在项目的 .Build.cs 文件中，确保 PublicDependencyModuleNames 行如下所示：

```
PublicDependencyModuleNames.AddRange(new string[] { "Core",
"CoreUObject", "Engine", "InputCore", "HeadMountedDisplay",
"UMG", "NavigationSystem" });
```

现在我们将能够使用 NavigationSystem 模块中的代码。在 MainCharacter.cpp 中，我们将向 BeginPlay 添加一些代码来观察路径查找算法的工作原理。我们将使用函数 FindPathToActorSynchronously，它将查找世界中给定 Actor 的路径。由于我们已创建类 ARotatingActor 并在世界中有一个该类的实例，我们将使用此对象作为路径查找算法的目标。

- 5. 在 BeginPlay 中，添加以下代码：

```
TSubclassOf<AActor> WorldClassObject =
ARotatingActor::StaticClass();
TArray<AActor*> ActorsOfClass;
UGameplayStatics::GetAllActorsOfClass(this,
WorldClassObject, ActorsOfClass);
if (ActorsOfClass.Num() > 0)
{
UNavigationPath* NavPath =
UNavigationSystemV1::FindPathToActorSynchronously(this,
GetActorLocation(), ActorsOfClass[0]);
if (NavPath->PathPoints.Num() > 0)
{
for (auto pt : NavPath->PathPoints)
{
DrawDebugSphere(GetWorld(), pt, 20.f, 12, FColor::Red, true);
}
}
}
```

首先，我们创建一个名为 WorldClassObject 的 TSubclassOf<AActor> 类型变量。这使我们能够拥有一个用于 GetAllActorsOfClass 函数的 UClass 变量（这是一个 UGameplayStatics 函数，因此如果您未包含正确的头文件，必须包含它）。我们使用 ARotatingActor::StaticClass() 填充 WorldClassObject。然后我们创建一个名为 ActorsOfClass 的 AActor* 类型 TArray，并通过调用 GetAllActorsOfClass 填充它，就像我们在之前章节中所做的那样。世界中所有 ARotatingActor 类的实例现在都将存储在 ActorsOfClass 中。我们使用 Num() 检查此数组是否包含元素，Num() 返回元素数量。如果该数字不是 0，我们继续。

然后我们创建一个名为 NavPath 的 UNavigationPath* 类型新变量。这是一种数据结构，旨在保存由路径查找算法生成的导航路径的路径信息。然后我们调用函数 UNavigationSystemV1::FindPathToActorSynchronously，它为我们生成路径。

- 第一个参数是世界上下文对象，对此来说这足够了。
- 第二个参数是路径的起始位置，我们传入 GetActorLocation，以便路径从角色的位置开始。
- 下一个参数是将作为路径查找算法目标的 Actor。我们传入

