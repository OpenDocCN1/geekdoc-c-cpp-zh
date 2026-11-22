

## 渲染 3D 游戏世界

构建一个视觉上令人信服的 3D 游戏世界不仅仅是显示单个 3D 模型。它包含玩家角色、多个 NPC、地形或关卡地图、光照、阴影、粒子系统等效果，以及天空或远处风景等沉浸式背景。

挑战不仅在于让这些元素看起来很好，还在于高效地渲染它们，以便游戏在大型或复杂场景中依然保持流畅。

本章将探讨几种关键的 3D 渲染技术，并展示如何将它们整合到一个连贯的游戏场景中。

在本章中，我们将涵盖以下主要主题：

- 渲染替身（广告牌）
- 使用粒子系统渲染视觉效果
- 多通道渲染效果
- 创建大型室外地形

本章结束时，你将能够渲染一个包含地形、天空盒、玩家和 NPC 以及场景道具（如树木和建筑物）的完整游戏世界，并使用粒子系统制作动画视觉效果。

## 技术要求

从 GitHub 下载 Knight Visual Studio 解决方案。仓库链接如下：https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main

本章的演示项目位于 Knight Visual Studio 解决方案中（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight），具体位于以下项目名称下，用于本章介绍的渲染功能：

| 项目名称 | 描述 |
| --- | --- |
| Demo7Billboard | 该项目在 Knight 中实现广告牌组件。 |
| Demo7Particle | 该示例项目实现粒子系统。 |
| Demo7PCFShadow | 该示例项目实现带软边的实时阴影。 |
| Demo7HMap | 该项目实现基于高度图的地形。 |
| Demo7QuadTreeTerrain | 该示例演示如何使用细节层次渲染大规模地形。 |
| Demo7SkyBox | 该项目实现天空盒的渲染。 |

表 7.1 – 本章使用的示例项目

## 渲染替身（广告牌）

许多移动生存游戏渲染成千上万的僵尸，即时战略游戏则通过不为每个单位使用完整 3D 模型，来流畅地渲染大量军队。相反，它们依赖广告牌——带有纹理的、始终面向摄像机的平面四边形。广告牌的表面通常始终与摄像机对齐，在保持几何简单且性能高的同时，营造出 3D 幻觉。

广告牌通常用于以下场景：

- 粒子：每个粒子（烟雾、火焰、爆炸、尘埃）都是一个小的、面向摄像机的四边形，在无需复杂几何体的情况下提供体积感。
- 植被/树木：远处的植物渲染为四边形以降低渲染开销；从远处看，差异几乎不可察觉。
- 光晕/发光：太阳眩光或车灯发光可以是带有加法纹理的简单广告牌，以低成本实现逼真效果。
- 人群：当不需要高度细节时，大型远处人群可以轻松用广告牌表示。
- 3D 中的 UI 叠加层：血条和图标始终面向摄像机，因此在任何角度都保持可读。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_235_0.png)

图 7.1 – 使用广告牌渲染大量对象以实现高性能

广告牌技术是渲染大量对象实例的一种简单有效的优化。在下一节中，我们将学习如何在 Knight 中实现它。

## 让 2D 看起来像 3D

使用广告牌时，对象的方向会不断更新，以确保其面向摄像机。这可以通过以下任一方式实现：

- 在 CPU 上，根据摄像机位置在每帧直接调整广告牌的方向。
- 通过 GPU 上的着色器计算，在顶点着色器或几何着色器中处理旋转。

广告牌技术可以根据应用程序以不同方式实现：

- 轴对齐广告牌：仅绕特定轴（例如垂直轴）旋转以面向摄像机，适用于即使摄像机倾斜角度变化也应保持直立的对象，例如开放世界环境中的树木或草地。
- 屏幕对齐广告牌：始终面向摄像机并忽略世界方向。

Demo7Billboard 演示了广告牌技术的基本用法。运行演示并按住鼠标右键旋转摄像机。演示默认使用轴对齐广告牌，如图 7.2 左侧所示。

打开 Demo7Billboard.cpp 并取消第 74 行的注释：

```
//billboard->AlignType = SCREEN_ALIGNED;
```

这将把对齐模式更改为屏幕对齐广告牌。现在运行演示并围绕摄像机旋转。广告牌将始终面向摄像机并像 2D 图像一样与屏幕对齐，如图 7.2 所示的截图右侧：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_236_0.png)

图 7.2 – 屏幕对齐广告牌（左）与轴对齐广告牌（右）

现在是时候学习如何在 Knight 中实现广告牌渲染了。你还记得在第 1 章中我们介绍了 Component 类——Knight 中的基础图形单元吗？

在本示例中，我们将演示如何扩展 Component 基类来渲染广告牌。这是一个绝佳的机会，可以亲手实践扩展 Knight 功能。本示例结束时，你将更清楚地了解如何自定义和增强 Knight 以满足你的特定需求。

我们通过扩展 Component 基类来定义 BillboardComponent 类（在 BillboardComponent.h 中）：

```
class BillboardComponent : public Component {
public:
    BillboardComponent();
    ~BillboardComponent();
    void Update(float ElapsedSeconds) override;
    void Draw() override;
    Texture2D texture = { 0 }; //billboard texture
    Rectangle source = { 0 }; //source rectangle
    Vector2 size = { 0 }; //size of billboard
    Vector2 origin = { 0 }; //the "pivot" point
    Color tint = WHITE; //tint color
    BillboardAlignType AlignType = UPWARD_ALIGNED;
    friend SceneActor; //for quick access related class
};
```

Component 的工作流与我们之前所有演示项目中使用的主程序结构一致。Component 类包含其自身的 Update() 函数，允许 CPU 处理更新逻辑或管理状态更改等任务。

Component 还包含 Draw() 函数，当拥有此 Component 的 SceneObject 或 SceneActor 作为 Knight 渲染过程的一部分调用其自身的 Draw() 函数时，将调用该函数。

代码实现在 BillboardComponent.cpp 中。在以下代码片段中，我们使用 billup 向量 {0,1,0} 作为默认值来渲染 Y 轴对齐广告牌。但是，如果设置为 SCREEN_ALIGNED，我们将从视图矩阵获取 up 向量。我们需要使用 raylib 的 DrawBillboardPro() 函数来绘制广告牌，以便可以正确控制对齐方式的指定：

```
void BillboardComponent::Draw()
{
    Vector3 billup = { 0, 1, 0 };
    SceneCamera* pSC = this->SceneActor->GetMainCamera();
    if (pSC != NULL) {
        if (AlignType == SCREEN_ALIGNED) {
            Matrix matView = rlGetMatrixModelview();
            billup = { matView.m1, matView.m5, matView.m9 };
        }
    }
    DrawBillboardPro(*pSC->GetCamera3D(), texture, source, this->SceneActor->Position, billup, size, origin, 0, tint);
}
```

如果不知道当前摄像机朝向哪里，广告牌将无法工作。因此，我们将从附加此广告牌组件的 SceneActor 获取它。Knight 使用 raylib 的便捷 API DrawBillboardPro() 来绘制广告牌。我们需要提供摄像机信息、位置、缩放和着色颜色。

由于 Knight 自动处理场景中所有组件的渲染，因此无需像之前其他演示项目那样在主应用程序类中显式调用其 Draw() 函数。我们只需处理广告牌 SceneActor 和 BillboardComponent 的创建，并在 Demo7Billboard.cpp 的 Start() 函数中设置初始值。

在本示例中，我们希望在随机位置创建 100 个广告牌。为此，我们可以使用标准库的随机数生成器 uniform_real_distribution，如下所示：

```
std::random_device rd;
std::mt19937 gen(rd());
std::uniform_real_distribution<float> dist(-5.0f, 5.0f);
```

上述代码将为我们准备一个随机数分布器 dist，它生成 [-5,5] 之间的随机值。让我们看看代码实现：

```
for (int i = 0; i < 100; i++) {
    SceneActor* imposter = _Scene->CreateSceneObject<SceneActor>("Billboard Object");
    imposter->Scale = Vector3{ 1, 1, 1 };
    imposter->Position = Vector3{ dist(gen), 0.5f, dist(gen) };
    imposter->Rotation = Vector3{ 0, 0, 0 };
    BillboardComponent* billboard = imposter->CreateAndAddComponent<BillboardComponent>();
    //initialize billboard
    billboard->texture = billboardImage;
    // Entire billboard texture, source is used to take a segment from a larger texture.
    billboard->source = { 0.0f, 0.0f, (float)billboard->texture.width, (float)billboard->texture.height };
}
```

