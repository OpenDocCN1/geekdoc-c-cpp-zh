

现在我们可以在构造函数中初始化变量，定义重叠函数，并将它们绑定到重叠事件。

- 3. 在 FloorSwitch.cpp 的构造函数中，在 PrimaryActorTick.bCanEverTick = true; 下方添加：

```
TriggerBox = CreateDefaultSubobject<UBoxComponent>(TEXT("TriggerBox"));
RootComponent = TriggerBox;

TriggerBox->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
TriggerBox->SetCollisionObjectType(ECollisionChannel::ECC_WorldStatic);
TriggerBox->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Ignore);
TriggerBox->SetCollisionResponseToChannel(ECollisionChannel::ECC_Pawn, ECollisionResponse::ECR_Overlap);

TriggerBox->SetBoxExtent(FVector(62.f, 62.f, 32.f));

FloorSwitch = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("FloorSwitch"));
FloorSwitch->SetupAttachment(GetRootComponent());

Door = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Door"));
Door->SetupAttachment(GetRootComponent());
```

我们创建 TriggerBox 并将其设置为 RootComponent。然后我们使用 SetCollisionEnabled 将碰撞启用属性设置为 QueryOnly。这是我们在第 8 章 – 碰撞中学习过的同一个碰撞启用属性。这是下图中显示的属性：

![](img/a1b5599f48baeb859393ce93e4e978a5_366_0.png)

### 图 9.52：显示碰撞启用属性

存在一个名为 ECollisionEnabled 的枚举，其中包含我们可以在 C++ 中用来设置此属性的碰撞启用选项。由于我们选择了 ECollisionEnabled::QueryOnly，碰撞启用属性将显示为 Query Only，一旦我们从 FloorSwitch 创建蓝图，我们的盒子组件将如上图所示显示正确的属性。

我们还使用 SetCollisionObjectType 函数来设置其类型。存在一个名为 ECollisionChannel 的枚举，其中包含不同对象类型的选项。这是我们在第 8 章 – 碰撞中学习过的同一个对象类型。我们将 ECollisionChannel::ECC_WorldStatic 传递给 SetCollisionObjectType 以将其对象类型更改为世界静态，如下图所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_366_1.png)

### 图 9.53：显示对象类型属性

然后我们使用 SetCollisionResponseToAllChannels，允许我们将所有碰撞响应设置为特定的碰撞响应。存在一个名为 ECollisionResponse 的枚举，其中包含这些响应。我们选择了 ECollisionResponse::ECR_Ignore，结果所有通道的响应都被设置为忽略。我们还使用了 SetCollisionResponseToChannel 函数，该函数允许我们选择一个通道并直接设置其响应。我们通过将 ECollisionChannel::ECC_Pawn 作为第一个参数传入来选择 Pawn 通道，并通过将 ECollisionResponse::ECR_Overlap 作为第二个参数传入将其设置为重叠。结果如下图所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_367_0.png)

### 图 9.54：显示碰撞响应

然后我们调用 SetBoxExtent 来设置盒子组件的尺寸，而无需影响其缩放属性。这样，盒子组件将采用我们想要的尺寸，而不会影响其他组件，因为盒子组件是根组件，其他组件都附加到它上面，如果我们更改盒子组件的变换属性，它们也会受到影响。

接下来，我们创建 FloorSwitch 和 Door 静态网格组件，并将它们附加到 RootComponent。

- 4. 为了使这些类型可用，将以下包含添加到 FloorSwitch.cpp 的顶部：

```
#include "Components/BoxComponent.h"
#include "Components/StaticMeshComponent.h"
```

现在我们可以设置重叠函数。

- 5. 在 Tick 函数定义下方，添加：

```
void AFloorSwitch::OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
}
```

```
void AFloorSwitch::OnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex)
{
}
```

在 BeginPlay 中，在 Super::BeginPlay(); 下方，添加：

```
TriggerBox->OnComponentBeginOverlap.AddDynamic(this, &AFloorSwitch::OnOverlapBegin);
```

```
TriggerBox->OnComponentEndOverlap.AddDynamic(this, &AFloorSwitch::OnOverlapEnd);
```

现在我们必须决定当角色与盒子组件重叠时该做什么。返回到虚幻引擎编辑器。

基于 FloorSwitch 创建一个蓝图，并将其放置在 Chapter9 文件夹中。将其命名为 FloorSwitch_BP。

到目前为止，视口中只有盒子组件。

![](img/a1b5599f48baeb859393ce93e4e978a5_368_0.png)

### 图 9.55：FloorSwitch_BP 视口中的盒子组件

我们准备为 FloorSwitch 和 Door 静态网格组件选择静态网格。

- 6. 对于 FloorSwitch，选择 Shape_Cube，在详细信息面板中，在变换下，将其位置的 Z 分量设置为 -80.0。

![](img/a1b5599f48baeb859393ce93e4e978a5_369_0.png)

### 图 9.56：选择 Shape_Cube 并将其 Z 位置设置为 -80.0

- 7. 现在对于 Door，对于静态网格选择 Shape_Cube 并将其变换属性更改为下图所示的属性。

![](img/a1b5599f48baeb859393ce93e4e978a5_369_1.png)

### 图 9.57：Door 静态网格的变换设置

现在我们有一个地板开关和一扇门。我们现在希望当角色重叠盒子组件时升起门，并且还希望稍微降低地板开关。我们可以使用时间轴来实现这一点，这是一个特定的蓝图节点，允许我们随时间更改值。

## 创建时间轴

我们准备创建一个时间轴。

在 FloorSwitch_BP 的事件图中，右键单击并搜索“timeline”并选择添加时间轴并将其命名为 FloorSwitch 时间轴。

双击 FloorSwitch 时间轴节点，您将看到以下内容：

![](img/a1b5599f48baeb859393ce93e4e978a5_370_0.png)

### 图 9.58：FloorSwitch 时间轴

从左侧图标中，就在 Viewport、Construction Script、Event Graph 和 FloorSwitch Timeline 选项卡下方，选择 f+ 图标。这将添加一个浮点轨道——一条可以随时间更改浮点值的轨道。将此轨道命名为 DoorTrack。在轨道中，按住 SHIFT 并左键单击图表区域以创建一个点。再次单击以创建第二个点，您将看到一条连接它们的线。

![](img/a1b5599f48baeb859393ce93e4e978a5_370_1.png)

### 图 9.59：带有两个点的 DoorTrack

每个点都有两个关联值：时间和值。如果单击其中一个点，它将高亮显示为橙色，时间和值将显示在图表顶部。选择最左侧的点，将时间设置为 0.0，值设置为 0.0。选择最右侧的点，将时间设置为 1.5，值设置为 300.0。这些文本框左侧有两个图标：水平适应和垂直适应。单击这两个图标。它们由水平和垂直双向箭头组成，如图 9.60 所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_370_2.png)

### 图 9.60：水平适应和垂直适应

现在图表区域已缩放以容纳各位置的点。连接这些点的线表示给定时间时轨道值将是多少。不过，值不是线性变化，而是以更平滑的方式变化会更好。我们可以通过右键单击每个点并选择 Auto 来实现这一点。

![](img/a1b5599f48baeb859393ce93e4e978a5_371_0.png)

### 图 9.61：使用 Auto 平滑曲线

现在图表平滑且呈曲线。您可以使用右键单击每个点时看到的其他选项来更改曲线。尝试这些选项留给读者作为练习。带有曲线的图表如下图所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_371_1.png)

### 图 9.62：带有平滑曲线的图表

现在我们有一个轨道，它将根据轨道开始以来经过的时间来确定输出浮点值的值。我们将很快学习如何使用这些信息。但首先，我们将在此时间轴中为地板开关本身添加另一个轨道。再次单击 f+ 图标以创建一个新的浮点轨道。将此轨道命名为 FloorSwitchTrack。以与 DoorTrack 相同的方式添加两个点，对于第一个点，将时间设置为 0.0，值设置为 0.0。对于第二个点，将时间设置为 1.0，值设置为 -15.0。使用图 9.60 中的图标缩放水平和垂直适应。右键单击每个点并

