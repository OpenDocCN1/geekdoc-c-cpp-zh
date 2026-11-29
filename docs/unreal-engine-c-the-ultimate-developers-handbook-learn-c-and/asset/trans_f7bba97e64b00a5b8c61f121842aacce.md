

![](img/a1b5599f48baeb859393ce93e4e978a5_196_0.png)

### 图 5.17: 事件打印级别节点

我们可以在此处在蓝图中定义打印级别功能的功能。

- 6. 从输出执行引脚拖出并释放。然后输入“打印字符串”并选择 打印字符串。

![](img/a1b5599f48baeb859393ce93e4e978a5_196_1.png)

### 图 5.18: 从打印级别调用打印字符串

- 7. 在事件图中右键单击并输入“获取 Actor 级别”，然后选择 获取 Actor 级别。您现在将看到一个 Actor 级别节点。

- 8. 将 Actor Level 的输出引脚拖入 打印字符串 节点的输入 字符串 引脚中。将自动出现一个从整数到 字符串 的转换节点，为您执行转换。

![](img/a1b5599f48baeb859393ce93e4e978a5_196_2.png)

### 图 5.19: 实现事件打印 Actor 级别

现在当调用打印级别时，事件图中定义的功能将被执行。我们只需在某处调用该函数。我们可以从 `Tick` 事件调用该函数。

- 9. 从 `Check Lifetime` 的输出执行引脚拖出，输入“打印级别”并选择 `Print Level`。

![](img/a1b5599f48baeb859393ce93e4e978a5_197_0.png)

### 图 5.20: 在开始游戏中调用打印级别

现在，`Print Level` 函数将在每帧被调用，将 `Actor Level` 的当前值打印到屏幕上。

通过按下 `Play` 并注意 `Print String` 函数的结果在 `Viewport` 中刷屏来测试这些函数。然后在 `World Outliner` 中选择 `FirstActor_BP`，并查看 `Actor Level` 变量实时更新，每帧增加 1。

在本书中使用这些功能，我们将获得更多经验。现在我们已经尝试过它们，准备好进入 `Actor` 类的下一个功能：组件。

## 组件 – 添加静态网格

`Components` 是属于其他对象的对象。`Actor` 通常需要在世界中具有可视化表示，这通常以网格的形式出现。我们的项目中已有多个网格，这要归功于我们在创建项目时选择了包含入门内容。

虽然我们可以轻松地从 `Blueprint Editor` 中添加组件，但我们可能希望在 C++ 中创建组件，以便拥有一个可在游戏代码中访问该组件的变量。我们将创建类型为 `StaticMeshComponent` 的组件，并将其暴露给蓝图。

- 1. 在 `ActorLifetime` 和 `ActorLevel` 变量下方，添加：

```
UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category
= "Learning About Components")
class UStaticMeshComponent* FirstActorMesh;
```

我们已创建一个指向 StaticMeshComponent 的指针。虽然派生自 Actor 类型的类名称以 A 开头，但 StaticMeshComponent 类型名称以 U 开头，表明它基于 UObject 类，并且不是 Actor。您还会注意到 class 关键字的使用。这被称为前向声明——一种告诉编译器相关类的头文件未包含在当前文件中，但将在后面某处包含的方法。当编译器在不包含定义该头文件的文件中遇到 UStaticMeshComponent 类类型时，这能满足编译器的要求。不过，如果该特定类型的变量最终被使用，编译器会期望看到该头文件。我们将在 .cpp 文件中使用该变量，因此需要在那里包含一个头文件。通过在 .h 文件中对其进行前向声明，我们规避了在此处包含其头文件的要求，从而只需在真正需要的地方（即 .cpp 文件）包含它。通过将头文件包含量保持在最低限度，我们可以减少代码膨胀（代码不必要地变大的趋势）。

那么，我们如何知道需要为 UStaticMeshComponent 类型包含哪个头文件呢？一种方法是查看 Unreal Engine 官方文档。通过在您喜欢的搜索引擎中搜索“UE4 UStaticMeshComponent”，或直接访问 Unreal Engine 官方文档页面 https://docs.unrealengine.com，您可以搜索相关类类型的文档。搜索 UStaticMeshComponent 将带您进入该类的文档，显示其继承层次结构，以及其他信息，包括使用该类必须包含的头文件。

### 继承层次结构

- UObjectBase
- UObjectBaseUtility
- UObject
- UActorComponent
- USceneComponent
- UPrimitiveComponent
- UMeshComponent
- UStaticMeshComponent
- UControlPointMeshComponent
- UGizmoHandleMeshComponent
- UInstancedStaticMeshComponent
- ULandscapeMeshProxyComponent
- UMaterialBillboardComponent
- UProceduralMeshComponent

### 参考资料

| 模块 | 引擎 |
|---|---|
| 头文件 | /Engine/Source/Runtime/Engine/Classes/Components/StaticMeshComponent.h |
| 包含 | #include "Components/StaticMeshComponent.h" |

### 图 5.21: UStaticMeshComponent 的文档页面

因此，我们将在 FirstActor 的 .cpp 文件中使用此处给出的包含语句。

- 2. 将以下行添加到 FirstActor.cpp 文件中，位于 #include "FirstActor.h" 正下方：

```
#include "Components/StaticMeshComponent.h"
```

现在，当我们在 .cpp 文件中使用该类型时，它将被定义，编译器也会很高兴。

因此，我们现在有一个名为 FirstActorMesh 的变量，类型为 UStaticMeshComponent*，它是一个指针。但我们并未实际创建该类型的实例。我们只是拥有一个指针，即指向内存位置的地址，但我们需要实际创建一个 StaticMeshComponent 来填充该内存位置。我们在第 4 章 – C++ 编程基础中了解到，可以使用 new 关键字动态创建新对象，但之后我们需要跟踪它，并在使用完毕时使用 delete 关键字将其删除。但在 Unreal Engine 中，我们有垃圾回收，因此通常不使用 new 关键字。那么，我们如何构造组件呢？

事实证明，有一种特殊的 **工厂函数**（一种创建新对象并返回该对象的函数），专门用于在对象的 **构造函数** 中创建新的 **子对象**（属于给定对象的组件）。该函数称为 CreateDefaultSubobject，它是一个模板函数（有关模板函数的更多信息，请参阅 _第 4 章 – C++ 编程基础_）。

- 3. 我们将通过在构造函数中添加以下行来创建新组件，位于 PrimaryActorTick.bCanEverTick = true; 正下方：

```
FirstActorMesh =
CreateDefaultSubobject<UStaticMeshComponent>
(TEXT("FirstActorMeshComp"));
SetRootComponent(FirstActorMesh);
```

CreateDefaultSubobject 函数接受一个模板类型参数，我们为其提供 UStaticMeshComponent。括号中的参数是一个 TEXT 宏，我们在其中为组件提供一个文本标签（用于在内部对该对象进行标记）。此函数调用会构造一个 UStaticMeshComponent 类型的对象并返回其地址。然后，我们可以将该地址存储在我们创建的名为 FirstActorMesh 的指针变量中。

- 4. 现在我们已创建新组件，请返回到 `FirstActor_BP` 的 **蓝图编辑器** 中，并在我们的 **组件** 面板中查看 FirstActorMesh：

![](img/a1b5599f48baeb859393ce93e4e978a5_200_0.png)

### 图 5.22: 我们的 FirstActorMesh 组件

- 5. 单击此组件以将其选中。选中后，详细信息面板将显示新静态网格组件的属性。

![](img/a1b5599f48baeb859393ce93e4e978a5_201_0.png)

### 图 5.23: 静态网格组件的详细信息面板

在这些属性中，有一个静态网格属性。可以从下拉菜单中用静态网格填充它。

- 6. 从下拉列表中选择 Shape_QuadPyramid。网格将出现在蓝图编辑器的视口中。

![](img/a1b5599f48baeb859393ce93e4e978a5_201_1.png)

### 图 5.24: 为静态网格属性选择金字塔

