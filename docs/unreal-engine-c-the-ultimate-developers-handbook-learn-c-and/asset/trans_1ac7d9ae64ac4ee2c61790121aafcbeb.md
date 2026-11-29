

![](img/a1b5599f48baeb859393ce93e4e978a5_237_0.png)

图 7.1: Epic Games Launcher 中的虚幻引擎选项卡

从此处，单击顶部的 Marketplace 图标。

![](img/a1b5599f48baeb859393ce93e4e978a5_237_1.png)

图 7.2: Epic Games Launcher 中的 Marketplace 选项卡

从此处，您可以向下滚动以浏览 Marketplace 中的项目，也可以选择类别进行浏览，或搜索特定主题。如果单击 Free，则可以选择 Epic Games Content 和 Permanently Free Collection。在此处，您将看到 Marketplace 中始终免费的资产。您也可以选择 Epic Games Content。这是 Epic Games 为开发者提供用于其项目的内容。单击 Permanently Free Collection 或 Epic Games Content，并选择市场中包含环境资产的项目。为跟随本章学习，请选择 Soul Cave。

![](img/a1b5599f48baeb859393ce93e4e978a5_238_0.png)

图 7.3: 在 Marketplace 中选择免费项目

这将带您进入该项目的登陆页面，您可以单击 Free 按钮来获取它。这样做后，按钮将显示 Add to Project。单击此按钮，系统将提示您选择要将资产添加到的项目。选择 FirstGame 项目并单击 Add to Project。Add to Project 按钮将被进度条替换：

![](img/a1b5599f48baeb859393ce93e4e978a5_238_1.png)

图 7.4: 从 Marketplace 添加资产包的进度条

进度条完成后，资产将出现在您的项目中。在 Content Browser 中，您将看到一个名为 Soul Cave 的文件夹。打开此文件夹，并在其中打开 Maps。此文件夹中将有多个地图。双击 LV_Soul_Cave。

在加载关卡时，您将在屏幕右下角看到一条显示“Compiling Shaders”的消息，在完成之前，关卡将看起来大多是灰色几何体。但是，一旦着色器编译完成，关卡将看起来像一个完整的环境，如下图所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_239_0.png)

图 7.5: Soul Cave 关卡

现在我们有了一个关卡，可以在 Project Settings 中将此关卡设置为默认启动关卡。进入 Project Settings，选择 Maps and Modes，并在 Default Maps 中将 Editor Startup Map 和 Game Default Map 设置为 LV_Soul_Cave。

![](img/a1b5599f48baeb859393ce93e4e978a5_239_1.png)

图 7.6: Editor Startup Map 和 Game Default Map

Editor Startup Map 是编辑器加载时默认加载的地图。Game Default Map 是在没有其他关卡加载时默认加载的地图。

现在我们有了可用的关卡，让我们来获取一些 Character 资产。

## 将 Character 添加到我们的项目中

现在我们需要一个比 Epic Games 默认 Mannequin 更具原创性的 Character 资产。在 Marketplace 中，选择 Free -> Epic Games Content，并查看 Paragon Characters。这些是 Epic Games 在决定停止开发游戏 Paragon 时免费发布给 Unreal Engine 开发者的 AAA 质量资产。这是他们一方的慷慨之举，因为发布给 Unreal Engine 开发者的高质量资产总价值高达数百万美元。对于本项目，我们将选择一个专为近战战斗设计的 Character。The Countess Character 非常适合此用途，因此我们将选择它。以获取 Soul Cave 包相同的方式获取该资产，并将其添加到您的项目中。

![](img/a1b5599f48baeb859393ce93e4e978a5_240_0.png)

**图 7.7: Epic Paragon 资产中的 Countess Character**

资产加载到项目中完成后，您将在 Content Browser 中看到一个名为 ParagonCountess 的新文件夹。在 ParagonCountess -> Characters -> Heroes -> Countess -> Meshes 中，您可以看到此 Character 的网格资产。就像加载 Soul Cave 关卡时需要等待着色器编译一样，我们必须允许对网格进行着色器编译。请注意，此资产是一个骨骼网格资产，与我们已经熟悉的静态网格资产不同。您可以通过将鼠标光标悬停在资产上并查看显示“SM_Countess (Skeletal Mesh)”的弹出框来看到这一点。名称中的 SM 部分是一个典型的前缀，用于让开发者知道该资产是静态网格还是骨骼网格。

## 静态网格与骨骼网格的区别

静态网格资产是一个简单的几何体。它包含网格信息以及一个或多个可应用于其上的材质。例如，我们在第 2 章“Actor Creation and Blueprints”中使用的黄色沙发就是静态网格。

骨骼网格是带有骨骼的网格——骨骼是骨骼（有时称为关节）的分层框架，其行为在许多方面类似于生物中的真实骨骼。骨骼可以被编程为按特定序列（动画）移动，而网格资产会随之适应骨骼的配置。因为游戏角色在游戏过程中通常需要变形为各种配置（例如行走、奔跑或攻击时），Character 类中的 Mesh 变量为 USkeletalMeshComponent 类型。

由于 Countess Character 的网格是骨骼网格，这意味着如果向骨骼提供动画数据，它就能够变形和扭曲。幸运的是，我们添加的 Countess 资产包包含大量动画！在 Content Browser 中，导航至 ParagonCountess -> Characters -> Heroes -> Countess -> Animations。通过在 Search Bar 中搜索“sprint”或向下滚动手动查找，找到名为 Sprint_Fwd 的资产。双击它。这将打开 Animation Editor，Countess 网格将开始根据 Sprint_Fwd 动画资产中的信息移动：

![](img/a1b5599f48baeb859393ce93e4e978a5_242_0.png)

图 7.8: Sprint_Fwd 动画中的 Countess Character

Animation Editor 为您提供了一个 Viewport，您可以在其中观看动画播放。但是，请注意屏幕右上角的以下图标：

![](img/a1b5599f48baeb859393ce93e4e978a5_242_1.png)

图 7.9: Animation Editor 右上角的图标

这些图标提供快速访问与骨骼网格组件不同方面相关的各种编辑器。这是因为这些方面相互关联。让我们逐一了解它们。首先单击图 7.9 中的第一个图标 Skeleton。

在此处的 Skeleton Editor 中，您可以看到网格骨骼中的骨骼层次结构，如下图所示：

![](img/a1b5599f48baeb859393ce93e4e978a5_243_0.png)

图 7.10: Skeleton Tree 选项卡

您可以通过左键单击骨骼来选择任何骨骼，选定的骨骼将在网格上高亮显示，向您显示其位置。在 Skeleton Tree 面板中选择 upperarm_l，并在启用 Rotation Mode 的情况下旋转骨骼。手臂将随骨骼一起旋转，因为网格已绑定（编程为随骨骼的骨骼一起变形）。图 7.11 显示了向上旋转骨骼后的网格。

![](img/a1b5599f48baeb859393ce93e4e978a5_243_1.png)

图 7.11: 旋转 upperarm_l 骨骼的结果

现在按 CTRL + Z 撤销更改。现在在屏幕右上角，选择 Mesh 图标。

在此处，您可以在 Viewport 中看到网格，类似于 Skeleton Editor，但在此处，您可以在 Asset Details 面板中看到应用于网格的所有不同材质。

![](img/a1b5599f48baeb859393ce93e4e978a5_244_0.png)

图 7.12: 应用于 Countess 骨骼网格的材质

再次单击右上角的 Animation 图标。在屏幕右下角的 Asset Browser 中，您可以看到项目中与分配给 Countess Character 的骨骼关联的所有动画。

![](img/a1b5599f48baeb859393ce93e4e978a5_244_1.png)

