

## 模型加载陷阱

在 XNA 中让模型正确加载和渲染看似简单，但很快就会变成噩梦。以下是一些调试模型的技巧：

- 将 BasicEffect.EmissiveColor 设置为 White — 默认情况下，自发光颜色（物体反射的颜色）为黑色，这可能会隐藏纹理。
- 在将模型导入 XNA 之前进行三角化 — 所有 3D 图形在显示到显示器之前都会变成三角形，但大多数 3D 建模工具为了节省空间会存储复杂多边形，留给 XNA 来计算三角形，这可能导致模型出现“空洞”。最好使用 3D 建模工具中的三角化功能，以确保完整的三角形包含在模型数据中。
- 将 GraphicsDevice.RenderState.FillMode 设置为 WireFrame — 此属性可设置为 WireFrame，使 3D 对象仅以线框形式渲染，在追踪模型错误时很有用。
- 将模型纹理的生成操作设置为 None — 默认情况下，向内容项目添加图像时，文件的生成类型设置为 Compile，这会导致同一文件被重复处理。对于由模型引用的图像，将此项更改为 None 可以节省生成时间和空间。

## 碰撞检测

碰撞检测是确定两个对象是否相交的过程。在二维中，这涉及检查一个精灵是否与另一个精灵共享相同的像素；但在三维中，事情则复杂一些。

3D 碰撞检测最简单、最常用的方法是使用球体。每个 3D 对象都会分配一个包围该对象的球体。通过计算两个球体之间的距离来测试碰撞，如果该距离小于两个球体半径之和，则判定为碰撞。

表示球体只需要两个信息——一个表示位置的点和一个半径度量。XNA 提供了一个 BoundingSphere 结构，它包含一个用于位置的 Vector3 和一个用于半径的 float。BoundingSphere 提供两个方法来辅助碰撞检测——BoundingSphere.Intersects，仅用于测试相交；以及 BoundingSphere.Contains，如果第二个对象与球体相交、被球体包含或与球体不相交（两个对象之间没有重叠），则返回一个枚举值。

在以下代码中，我从之前的示例中获取 diamond VertexPositionColor 数组，并创建一个用于碰撞检测的 BoundingSphere。

```
diamondSphere = BoundingSphere.CreateFromPoints(
    from v in diamond select v.Position);
diamondSphere.Center = diamondPosition;
diamondSphere.Radius *= diamondScale;
```

完整的游戏代码可作为示例解决方案中“7_Collision_Detection”项目的一部分供下载。

既然我知道菱形的半径为 1，我本可以使用 new BoundingSphere(diamondPosition, diamondScale) 创建 BoundingSphere；然而，这种方法的优势在于不需要知道构成菱形对象的任何点的信息。

获取模型网格的 BoundingSphere 更加简单，因为一个已被创建并存储在 Mesh.BoundingSphere 中。然而，在使用此 BoundingSphere 之前，应用于网格的任何变换都必须应用于 BoundingSphere。

此示例展示了上一节中 robot 模型与我们的 diamond BoundingSphere 之间的碰撞检测：

```
Vector3 newPosition = robotPosition;
if (keys.IsKeyDown(Keys.Up))
    newPosition += Vector3.Transform(new Vector3(0, 0, 4 * eTime),
    Matrix.CreateRotationY(robotRotation));
else if (keys.IsKeyDown(Keys.Down))
    newPosition += Vector3.Transform(new Vector3(0, 0, -4 * eTime),
    Matrix.CreateRotationY(robotRotation));
```

```
Matrix newTransform = Matrix.CreateRotationY(robotRotation)
* Matrix.CreateTranslation(newPosition);
```

```
BoundingSphere robotSphere = robot.Meshes["Robot"].BoundingSphere;
robotSphere.Center = Vector3.Transform(robotSphere.Center, newTransform);
```

```
if (!robotSphere.Intersects(diamondSphere))
    robotPosition = newPosition;
```

```
robotTransform = Matrix.CreateRotationY(robotRotation)
* Matrix.CreateTranslation(robotPosition);
```

完整的游戏代码可作为示例解决方案中“7_Collision_Detection”项目的一部分供下载。

首先，使用新位置，以便在检测到碰撞时可以取消机器人的移动。将变换应用于移动，因为机器人可能面向任何方向，因此需要调整“前进”方向。计算出新位置后，将机器人的 BoundingSphere 移动到该位置，并执行碰撞测试。

球体有一个关键限制，即它们只代表网格空间的近似值，而不是网格实际占据的空间。如果一个对象是朝机器人发射的激光，玩家可能无法接受这种近似。

当单个球体不够时，一种流行的方法是在模型中添加不渲染但用于碰撞检测的球体。例如，机器人可以在身体周围有一个球体，上臂有一个，下臂有一个，头部和手部有一个。如果外部球体检测到碰撞，则可以对每个内部球体进行更高分辨率的检测测试。

XNA 还提供了 `BoundingBox`、`BoundingFrustum`，以及用于测试球体、盒体和锥体所有组合之间碰撞的重载。如果球体与网格不匹配，可以使用这些其他形状之一。然而，使用球体是最快的方法。

### 骨骼动画

在之前的示例中，我使用了所谓的 *刚体动画*。在刚体动画中，整个对象都会被动画化。如果我只想动画化手臂，我需要将手臂作为一个单独的网格，其中包含将其移动到正确位置所需的信息。在完整的游戏中，任何时候可能都有数百个网格，这很难跟踪。此外，如果我想变形网格，例如让圣诞老人的肚子颤抖，我需要了解网格内顶点的构成。骨骼动画可以解决这个问题。

正如名称所暗示，*骨骼动画* 修改附加到网格上的骨骼。骨骼由骨骼组成，每个顶点都包含一个权重值，该值决定顶点位置由每个骨骼的位置决定的程度。XNA Model 类不支持骨骼动画，但 XNA Framework 提供了添加此支持并在游戏中使用骨骼动画所需的一切。

> **这里有龙**
> 
> 使用 3D 文件格式的高级功能需要一点黑魔法和运气。即使是相同格式的相同模型，在不同的 3D 图形建模工具中也会有所不同。这些工具臭名昭著地会在奇怪的位置添加额外的变换信息。有时可以返回 3D 建模工具并删除不需要的变换；其他时候，则需要在 XNA 中查找并应用变换。
> 
> 我建议确定单一的 3D 建模工具，然后制作几个测试模型，以解决工具与 XNA 之间的任何问题，再深入模型创建。XNA 创作者俱乐部论坛位于 [http://creators.xna.com](http://creators.xna.com)，是了解特定工具和格式特性的绝佳来源。
> 
> 以下示例是在 Autodesk 的 Softimage Mod Tool Pro 中构建并导出为 FBX 的。

### 扩展内容管道

在将骨骼数据用于模型之前，需要从文件中提取数据并将其放入自定义对象中。流程概述如下：首先，提取骨骼数据，然后用自定义着色器替换不支持骨骼动画的默认 `BasicEffect` 着色器。这是通过内容管道处理器项目完成的，并创建了一个内容库项目来定义骨骼动画的数据结构。库项目由游戏项目和处理器项目共享。处理器项目从游戏的内容项目引用。理论就讲这些——现在付诸实践！

