# XNA 3D 入门指南











# XNA 3D入门

在早期的计算机图形学中，图形适配器仅支持 2D（二维）。游戏通过在图形适配器内存中设置像素颜色来创建一帧，然后告诉图形适配器激活缓冲区，这个简单的过程称为 _帧缓冲_。如果游戏是 3D（三维）的，这意味着程序员编写了 3D 到 2D 的转换方法，有时用 C 语言，常用汇编语言，从 3D 来源生成 2D 帧。

幸运的是，现在已不再是 1980 年，图形适配器的进步包括处理 3D 图像。借助 XNA，可以使用托管代码编写高性能的 3D 游戏，这些游戏可在 Windows PC 和 Xbox 360 上运行。3D 游戏开发从未像现在这样容易，但这并不意味着它很容易。学习 3D 图形编程中的术语和概念应该可以算作外语学分。

## 本书适合人群

本 Wrox Blox 是使用 XNA 进行 3D 游戏编程的入门指南，但并非 XNA 的入门指南。你应该熟悉 XNA 的基础知识（在 `http://creators.xna.com` 上学习几个教程应该就足够了），并且精通 C# 和 .NET 3.5。

虽然本 Wrox Blox 高层次地介绍了 3D 的概念，但并未深入探讨诸如计算向量叉积等细节。重点在于 XNA 框架中的方法以及何时使用它们。这是 3D 编程世界的入门指南，但如果你打算完成一个功能齐全的 3D 游戏，可能需要更深入地探索某些领域。希望本 Wrox Blox 已为你提供了足够的工具，以学习你所不知道的内容。

## 3D 概述

在 XNA 中，在游戏中使用 3D 内容的基本步骤如下：

- 加载或创建模型
- 设置摄像机
- 配置图形设备
- 配置基本效果（或 _着色器_）
- 渲染结果

一个游戏渲染 3D 对象的简单示例如下：

```
public class GameMain : Microsoft.Xna.Framework.Game {
    GraphicsDeviceManager graphics;
    VertexPositionColor[] diamond;
    Matrix cameraProjection, cameraView;

    public GameMain() {
        graphics = new GraphicsDeviceManager(this);
    }

    protected override void Initialize() {
        graphics.PreferredBackBufferHeight = 450;
        graphics.PreferredBackBufferWidth = 450;
        graphics.ApplyChanges();

        cameraProjection = Matrix.CreatePerspectiveFieldOfView(
            MathHelper.PiOver2, 1f, 1f, 10000f);

        cameraView = Matrix.CreateLookAt(
            new Vector3(0, 0, 4), Vector3.Zero, Vector3.Up);

        base.Initialize();
    }

    protected override void LoadContent() {
        diamond = new VertexPositionColor[] {
            new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
            new VertexPositionColor(new Vector3(-1, 0, 0), Color.Green),
            new VertexPositionColor(new Vector3(0, 1, 0), Color.Blue),
            new VertexPositionColor(new Vector3(0, 0, -1), Color.Red),
            new VertexPositionColor(new Vector3(0, 0, 1), Color.Green),
            new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
            new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
            new VertexPositionColor(new Vector3(0, -1, 0), Color.Green),
            new VertexPositionColor(new Vector3(-1, 0, 0), Color.Blue),
            new VertexPositionColor(new Vector3(0, 0, -1), Color.Red),
            new VertexPositionColor(new Vector3(0, -1, 0), Color.Green),
            new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
        };
    }

    protected override void Update(GameTime gameTime) {
        KeyboardState keys = Keyboard.GetState();
        if (keys.IsKeyDown(Keys.Escape))
            this.Exit();
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime) {
        graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
        graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
            graphics.GraphicsDevice, VertexPositionColor.VertexElements);
        BasicEffect effect = new BasicEffect(graphics.GraphicsDevice, null);
        effect.VertexColorEnabled = true;
        effect.Projection = cameraProjection;
        effect.View = cameraView;
        effect.World = Matrix.Identity;
        effect.Begin();
        foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
            pass.Begin();
            effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
                PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
            pass.End();
        }
        effect.End();
        base.Draw(gameTime);
    }
}
```

此代码可作为示例解决方案中“1_3D_Overview”项目的一部分供下载。

该类首先创建一个 GraphicsDeviceManager，用于访问显卡。在 Initialize 中，PreferredBackBufferHeight 和 PreferredBackBufferWidth 属性分别设置为所需的窗口高度和宽度。接下来的几行描述了摄像机，这部分内容将在后面详细介绍，但目前需要知道，投影是摄像机的镜头，而视图是位置和方向。

在 LoadContent 中，你会创建一个包含颜色信息的简单顶点列表。顶点是多边形上的一个点，在此示例中，它是一个三维菱形多边形。在 3D 编程中，通常将顶点集合称为网格。模型是指带有颜色或纹理数据（以及可能的动画数据）的网格或网格集合。

在 Draw 方法中，设置 VertexDeclaration 告诉 GraphicsDevice 正在发送什么类型的数据。在数据显示之前，会配置一个 basicEffect 着色器。

着色器是将在图形适配器的 GPU 上运行的代码，从而让 CPU 可用于其他任务，例如物理计算、输入处理、人工智能等。XNA 的着色器使用高级着色器语言（HLSL）编写，该语言类似于 C。着色器通常具有 .fx 扩展名。

乍一看，着色器分为两种类型——*顶点着色器* 和 *像素着色器*。*顶点着色器* 对正在渲染的顶点应用变换（例如更改其位置），而 *像素着色器* 处理颜色信息以确定屏幕上像素的颜色。着色器将在动画部分中更详细地介绍；目前，只需知道 `BasicEffect` 是 XNA 框架中包含的顶点和像素着色器。

我们菱形在屏幕上的位置由设置在 *effect* 上的 *Projection*、*View* 和 *World* 矩阵决定。投影和视图矩阵来自我们的摄像机，而 *World* 矩阵是模型空间映射到世界空间的方式。使用此矩阵可以将网格或模型调整到世界空间，例如缩放与游戏中其他模型相比太小的模型。

所有这些共同作用，产生了图 1 中所示相当乏味的屏幕。

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_5_0.png)

# 基础 3D 数学

在改进第一个示例之前，我必须先介绍一些 3D 数学。请继续跟随我——我保证这不会像那所大学微积分课程，那里有一个活得就是为了让学生挂科的邪恶教授！

## 右手法则

XNA 3D 使用的坐标系遵循 *右手法则*。这是一个简单的记忆法，用于记住 3D 空间中哪个方向为正。使用此记忆法时，伸出右手，使掌心朝向自己。握拳，将拇指向右伸展，食指向上，中指伸直并直接指向你自己。此时，你的手指分别指向各轴的正方向。





另一种记住这一点（我更偏好的一种）的方法是看向屏幕并举起你的右手。你的右手是X轴、Y轴和Z轴的正方向。向右移动时X值增加，向上移动时Y值增加，向屏幕前方移动时Z值增加。

关于绕轴的正旋转方向，想象自己站在屏幕后面。用右手伸出去抓住一个轴。你的手指绕轴缠绕的方向就是绕该轴旋转时的正方向。

## 使用矩阵

3D数学的核心是矩阵。矩阵可以被视为传送带上的一台机器，用于处理顶点。每个矩阵都被编程为对顶点执行变换，并且可以与其他矩阵组合以一次性执行多个变换。

严格来说，你使用的是4x4矩阵；每个矩阵都是一个包含四列和四行的值表。XNA在Matrix结构上提供了几个用于创建矩阵的静态方法，因此我不会深入探讨如何手动执行矩阵数学运算。用于创建矩阵的一些常用方法如下表所示：

| Matrix 静态方法 | 备注 |
|---|---|
| Matrix.CreateScale | 更改缩放（大小） |
| Matrix.CreateRotationX | 绕轴旋转 |
| Matrix.CreateRotationY | |
| Matrix.CreateRotationZ | |
| Matrix.CreateFromAxisAngle | |
| Matrix.CreateFromQuaternion | |
| Matrix.CreateTranslation | 平移（移动）给定量 |
| Matrix.CreateLookAt | 用于创建视图矩阵 |
| Matrix.CreatePerspective | 用于创建透视矩阵 |
| Matrix.CreatePerspectiveFieldOfView | |
| Matrix.CreatePerspectiveOffCenter | |
| Matrix.CreateOrthographic | |
| Matrix.CreateOrthographicOffCenter | |
| Matrix.CreateWorld | 用于创建世界矩阵 |

除此之外，还有用于矩阵数学的方法以及诸如Matrix.CreateShadow之类的专用方法，它会根据光照方向将你的网格压平到一个平面上。所有这些方法（以及XNA框架中所有其他类似方法）都假设(0, 0, 0)是我们参考的X、Y、Z点。当我说要平移（移动）到(1, 2, 4)时，我实际上是说“从(0, 0, 0)移动到(1, 2, 4)”。因此，在组合矩阵时你应该遵循一个通用规则，称为ISROT（单位矩阵、缩放、旋转、环绕、平移），这将在后面讨论。

## 小数、双精度和浮点数，天哪！

你可能已经注意到，我一直在使用float而不是.NET中更常见的decimal类型。Decimal在软件中进行加、减、乘、除等运算。这样做的原因是所谓的浮点数不准确性问题。在CPU级别，一切都是二进制的，这对整数来说没问题，但将浮点数转换为二进制格式会出现问题——1.0可能会变成1.0000001或0.9999999。

在3D图形编程的世界里，这是可以接受的。在商业应用程序的世界里，这是不可接受的。想象一下，告诉某人因为计算机转换导致其账户差了几分钱！那么为什么3D编程可以接受这些“丢失的分钱”呢？简短的答案是“性能”。float和double在CPU本身上以单步执行计算，而decimal则分多个步骤：一步处理整数部分，一步处理小数部分，最后在最终步骤中合并结果。考虑到以每秒60帧运行的3D游戏中的计算数量，性能差异是显著的。除非绝对必要，否则请避免使用decimal。

编写代码时，在需要double的地方可以使用float。double到float的转换需要强制转换，并包含精度损失。通常，这种损失并不显著，但如果可能，请避免转换。

还需要注意的一个领域是测试float和double的值。以下代码可能永远不会被调用，因为myFloat中的值已经丢失了一些精度！

```
if(myFloat == 1.5f) // do something
```

考虑使用>=和<=来代替==，以确保捕获你预期的条件。

## 单位矩阵、缩放、旋转、环绕、平移（ISROT）

ISROT是按特定顺序组合矩阵的经验法则。I代表单位矩阵，这是一种什么都不做的特殊矩阵。可以将其视为将一个数乘以一；结果始终是该数。在XNA中不需要以单位矩阵开始，但这对入门有帮助。

ISROT中的下一个矩阵是S，代表缩放矩阵，它更改模型或你正在使用的单位的大小。3D模型通常与游戏不在同一比例下，甚至与其他模型也不在同一比例下。

R代表旋转，是接下来要应用的矩阵。旋转是围绕点0,0,0进行的。旋转可以围绕X轴、Y轴或Z轴，也可以围绕用Quaternion定义的任何任意轴进行，我将在后面讨论。需要记住的重要一点是，旋转是围绕对象的中心进行的。

O代表环绕，是平移和旋转的组合步骤，允许围绕另一个对象进行旋转。首先，将对象平移到它应该围绕的对象的距离处。其次，旋转对象以将其放置在父对象周围的正确位置。

最后，使用T，通过平移将对象移动到场景中的最终位置。这可以是直接位置，或者如果应用了环绕，则将其移动到父对象的位置。为了说明这一点，请考虑月球绕地球运行的示例。

首先，将月球缩放到我们场景的尺寸。接下来，旋转月球。（月球完成一次自转所需的时间与绕地球运行一周所需的时间相同，结果是我们总是看到月球的同一面。）要将月球移入轨道，按地球的半径（或一半宽度）移动它，然后通过旋转完成轨道，使月球与其周期中的正确位置对齐。最后，将月球移动到场景中地球的位置。在代码中，这可能如下所示：

```
Matrix scale        = Matrix.CreateScale(2f);
Matrix rotate       = Matrix.CreateRotationX(moonRotation);
Matrix orbit        = Matrix.CreateTranslation(0f, earthRadius, 0f)
                        * Matrix.CreateRotationZ(moonOrbit);
Matrix translate    = Matrix.CreateTranslation(earthPosition);
```

要组合矩阵，只需将它们相乘。你可以使用以下代码将上述所有操作存储在一个矩阵中：

```
Matrix moonMatrix = Matrix.Identity * scale * rotate * orbit * translate;
```

## 使用向量

XNA中的Vector结构是一个多功能的数字集合。从高中物理中你可能记得，向量是大小和方向。55 MPH（英里每小时）只是速度，要使其成为向量，需要一个方向，例如北。在XNA中，向量实际上只是一组数字。这些数字可能表示真正的向量、3D空间中的位置，或者字体颜色的红、绿、蓝值。

到目前为止，我只使用向量来表示3D空间中的一个点。如果我想使用向量在3D空间中的长度或角度，则假设向量从(0, 0, 0)开始。为了可视化这一点，请考虑以下向量：

```
Vector3 a = new Vector3(5f, 2f, 0f);
Vector3 b = new Vector3(0f, 5f, 0f);
```

在图表上绘制时，这些向量将如图2所示（为简化起见，Z轴为零）：

### 图2

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_9_0.png)

向量加法使用+运算符执行，并遵循头尾法则。该规则意味着将第二个向量的尾部（或起点）放在第一个向量的头部（或终点），如图3所示。

### 图3

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_9_1.png)

向量加法有助于计算对象的移动。例如，假设玩家向敌方机器人开了一枪激光枪。枪的起始位置将是第一个向量，激光应遵循的距离和方向将是第二个向量。两个向量的相加结果是激光的直线轨迹。

向量减法是第二个向量的逆向量的加法。向量的逆向量是一个长度相等但方向相反的向量。图4显示将向量b的逆向量加到向量a，结果是从a中减去向量b。

### 图4

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_9_2.png)

向量减法有助于计算两个对象之间的距离。距离的常见用途是碰撞检测。想象台球桌上的两个球，相互靠近，每个球都由一个向量表示。以下代码可用于查看它们是否相撞：



Vector3 cueBall = new Vector3(4f, 2f, 1f);
Vector3 nineBall = new Vector3(-3f, 2f, -1f);
Vector3 d = cueBall - nineBall;
if (d.Length() < ballRadius * 2) {
    // handle ball collision
}

`Vector3.Length` 方法用于获取距离向量的长度，然后测试该长度是否小于两个球的半径。这是一种非常常见且快速的碰撞检测方法，称为 *包围球*，将在碰撞检测部分介绍。

要缩放向量，请使用 * 运算符与 float 值或另一个向量。在之前的加法示例中，我想控制激光的速度，因此轨迹向量应按激光每秒移动的距离进行缩放。考虑时间因素，激光在每帧中的位置代码可能如下：

```
laserPos += laserDistPerSec * (float)gameTime.ElapsedGameTime.TotalSeconds;
```

有时计算向量的角度很有帮助。可以将向量视为描述一个直角三角形，其中 X、Y 和 Z 分量代表可能的直角边，长度代表斜边。这样你就可以使用三角函数的概念和函数。虽然我不会在这里深入讲解三角方程，但我会指出一个非常有用的三角函数，你可能不记得——反正切。

反正切是正切的反函数，它根据一条直角边与斜边之间的角度，返回直角三角形两条直角边的比值。反正切可以根据直角边的比值来求角度。但是，单独使用反正切并没有帮助，因为 ½ 和 -½ 的比值都是 0.5，但向量 (2, 4) 和 (-2, -4) 指向相反的方向！在使用反正切之前，你必须判断 X 是负数、零，还是处理这些特殊情况。幸运的是，.NET 提供了 `Math.Atan2` 方法，它能正确处理这些情况：

```
Math.Atan2( 2.0 , 4.0 )
0.46364760900080609
Math.Atan2 ( -2.0 , -4.0 )
-2.077945064588987
```

你可能会好奇，为什么我没有将结果从弧度转换为角度，这是因为我希望你以弧度思考。XNA 方法都需要弧度，而转换会增加不必要的步骤。Pi 约为 3.14，即 180 度（180°）。抽象类 `System.XNA.Framework.MathHelper` 提供了一些常用的弧度值，如下表所示：

| MathHelper 字段 | 弧度/角度值 |
| :--- | :--- |
| MathHelper.Pi | 3.14/180° |
| MathHelper.PiOver2 | 1.57/90° |
| MathHelper.PiOver4 | 0.79/45° |
| MathHelper.TwoPi | 6.28/360° |

使用角度时需要知道的最后一点信息是，角度零是圆的最右侧点；也就是说，如果圆以 (0, 0) 为中心，那么圆与正 X 轴相交的点就是零角度。

## 单位向量

如果向量的长度为 1，则称为单位向量。这些向量在向量之间查找方向时很有用。任何向量都可以使用 Normalize() 实例方法归一化为单位向量，或者使用静态版本创建给定向量的新归一化版本。为了展示单位向量的用途，我将定义一些示例中将引用的向量：

```
Vector3 a = new Vector3(5f, 5f, 0f);
Vector3 b = new Vector3(2f, 2f, 0f);
Vector3 c = new Vector3(2f, 0f, 0f);
Vector3 d = new Vector3(0f, 2f, 0f);
Vector3 e = new Vector3(0f, -2f, 0f);
```

我将所有 Z 轴值都保持为零，以便于可视化。在图表中，这些向量将如图 5 所示。

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_11_0.png)

图 5

Vector3.Dot 方法计算向量点积，可用于确定两个向量之间的角度。如果使用单位向量，则点积将在 –1.0 到 1.0 之间，并揭示角度的一些属性。

点积为 1.0 表示两个向量平行或方向相同：

```
Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b))
1.0
```

点积为 -1.0 表示两个向量方向相反：

```
Vector3.Dot(Vector3.Normalize(d), Vector3.Normalize(e))
-1.0
```

如果点积为 0.0，则向量成直角：

```
Vector3.Dot(Vector3.Normalize(c), Vector3.Normalize(d))
0.0
```

点积的符号还可以告诉我们两个向量之间的角度是锐角（小于 90°）还是钝角（大于 90°）：

```
Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(c))
0.707106769
Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(e))
-0.707106769
```

如果最后那个答案看起来奇怪，那是因为点积告诉我们关于角度的信息，但它本身不是角度。要从点积计算角度，请使用 arccos：

```
Math.Acos(Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(c)))
0.78539818051171917
Math.Acos(Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(e)))
2.3561944730780739
```

虽然点积可以提供角度，但它不描述方向。请考虑这两个角度：

```
Math.Acos(Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(d)))
0.78539818051171917
Math.Acos(Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(c)))
0.78539818051171917
```

这两个角度完全相同，但向量 c 和 d 在 b 的两侧！如果 b 代表炮塔，c 是玩家，那么使用点积进行旋转会导致炮塔背离玩家。要解决这个问题，你需要使用叉积。

叉积计算由两个向量创建的平面的垂直方向，称为法线（不要将法向量与归一化向量或单位向量混淆）。在渲染 3D 模型时，图形处理器使用法向量仅填充模型的前面或外部，而不浪费时间填充背面或内部（这称为背面剔除或剔除）。

叉积还可以用于确定点积的方向。叉积的结果是一个向量，它将指向正方向或负方向，指示炮塔应向哪个方向转动：

```
Vector3.Cross(b, d)
{X: 0 Y: 0 Z: 4}
Vector3.Cross(b, c)
{X: 0 Y: 0 Z:-4}
```

由于你需要围绕 Z 轴旋转 b（即炮塔），你可以使用叉积的符号与玩家 c 的点积来得到最终角度：

```
Math.Acos(Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(c)))
* Math.Sign(Vector3.Cross(b, c).Z)
-0.7853981805117917
```

## 使用四元数

数学部分快讲完了，但在继续之前，还有一个概念需要介绍。在之前的示例中，我将 Z 轴保持为零，但绕任意轴旋转怎么办？这时你需要四元数！

四元数是围绕向量的旋转。你可以使用 Quaternion 类显式创建四元数，也可以使用 Matrix.CreateFromAxisAngle 等方法隐式创建。四元数有时被表示为具有 X、Y、Z 和 W 分量的四维（4D）向量，但这些值可能不符合你的预期。请考虑以下两个向量：

```
Vector3 a = new Vector3(2f, 2f, 3f);
Vector3 b = new Vector3(2f, 2f, -3f);
```

我给这些向量赋予了相同的长度，以便轻松观察四元数的作用。利用你在向量部分学到的知识，可以计算叉积和旋转角度：

```
Vector3.Cross(a, b)
(X:-12 Y:12 Z:0)
Math.Acos(Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b)))
1.6296538180344839
```

观察叉积，不明显应该将点积乘以什么符号。即使我弄清楚了这部分，我也不能仅沿 X、Y 或 Z 轴旋转这个向量——我需要找出三个轴的组合。我真正想做的是围绕叉积旋转向量，我可以通过创建四元数来实现：

```
Quaternion q = Quaternion.CreateFromAxisAngle(
Vector3.Normalize(Vector3.Cross(a, b)),
(float)Math.Acos(Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b))));
```

请注意，我对叉积进行了归一化。之前我不关心数值，只关心符号，但现在数值将在旋转中发挥作用。在应用旋转之前，请看一下 q 的 X、Y、Z 和 W 值：

```
q
{X:-0.5144958 Y:0.5144958 Z:0 W:0.6859943}
```

你可能期望 w 与旋转值匹配，但并不接近。它也不匹配点积的值（-0.0588），更有趣的是，x、y 和 z 与归一化叉积向量（-0.71、0.71、0.0）也不匹配。如果我使用 Vector3、float 构造函数创建四元数，这些值就会匹配：



```
new Quaternion(Vector3.Normalize(Vector3.Cross(a, b)),
Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b)));
{X: -0.7071068 Y: 0.7071068 Z: 0 W: -0.05882351}
```

然而，这并不如预期般工作。四元数是黑魔法，是一个非常高级的概念，幸运的是，XNA 框架提供了简单的方法来使用它。要证明你的四元数 q 工作正常，你可以使用方法 Vector3.Transform 将由 q 创建的 Matrix 应用到向量 a，结果应该与向量 b 的值相同：

```
Matrix rot = Matrix.CreateFromQuaternion(q);
Vector3.Transform(a, rot);
{X: 0 Y: 0 Z: -1}
```

# 控制摄像机

3D 摄像机是 XNA 创作者俱乐部论坛上永无止境的问题来源。我将告诉你摄像机的秘诀，让使用它变得轻而易举。所有那些数学知识——ISROT、向量旋转、四元数——对摄像机的适用方式与对任何 3D 对象相同。

## 基础摄像机

将摄像机逻辑隔离到其自己的类中是一种良好的做法，因此我修改了第一个示例，在以下代码中使用 Camera 类：

```
public class Camera {
    public Matrix Projection;
    public Matrix View;
    public Matrix World;
    float distance;
    float rotation;
    float elevation;
    public Camera() {
        World = Matrix.Identity;
        Projection = Matrix.CreatePerspectiveFieldOfView(
            MathHelper.PiOver2, 1f, 1f, 10f);
        distance = 4f;
        rotation = 0f;
        elevation = 0f;
    }
    public void Update(GameTime gameTime) {
        KeyboardState keys = Keyboard.GetState();
        float timeScale = (float)gameTime.ElapsedGameTime.TotalSeconds;
        if (keys.IsKeyDown(Keys.Right))
            rotation += MathHelper.Pi * timeScale;
        else if (Keys.IsKeyDown(Keys.Left))
            rotation -= MathHelper.Pi * timeScale;
        else if (Keys.IsKeyDown(Keys.PageUp))
            elevation = MathHelper.Clamp(elevation + MathHelper.Pi * timeScale,
                -MathHelper.PiOver2 + 0.01f, MathHelper.PiOver2 - 0.01f);
        else if (Keys.IsKeyDown(Keys.PageDown))
            elevation = MathHelper.Clamp(elevation - MathHelper.Pi * timeScale,
                -MathHelper.PiOver2 + 0.01f, MathHelper.PiOver2 - 0.01f);
        else if (Keys.IsKeyDown(Keys.Up))
            distance -= 2f * timeScale;
        else if (Keys.IsKeyDown(Keys.Down))
            distance += 2f * timeScale;

        rotation = MathHelper.WrapAngle(rotation);
        elevation = MathHelper.WrapAngle(elevation);
        distance = MathHelper.Clamp(distance, 0f, 15f);

        UpdateView();
    }

    private void UpdateView() {
        Vector3 pos = new Vector3(0f, 0f, distance);
        Matrix transform = Matrix.CreateRotationX(elevation)
            * Matrix.CreateRotationY(rotation);
        Vector3.Transform(ref pos, ref transform, out pos);
        View = Matrix.CreateLookAt(pos, Vector3.Zero, Vector3.Up);
    }
}
```

完整的游戏代码可作为示例解决方案中“2_Camera”项目的一部分供下载。

然后可以在游戏中使用 Camera 类，只需对前一个示例进行少量更改：

```
public class GameMain : Microsoft.Xna.Framework.Game {
    GraphicsDeviceManager graphics;
    VertexPositionColor[] diamond;
    Camera camera;
    Matrix shadow;
    Vector3 orbitAxis;
    float orbitDistance;
    float orbitRotation;
    float orbitSpin;
    float orbitScale;
}
public GameMain() {
    graphics = new GraphicsDeviceManager(this);
}
protected override void Initialize() {
    graphics.PreferredBackBufferHeight = 450;
    graphics.PreferredBackBufferWidth = 450;
    graphics.ApplyChanges();
    camera = new Camera();
    Plane floor = new Plane(Vector3.Up, 2);
    Vector3 light = new Vector3(1f, 0f, 0f);
    shadow = Matrix.CreateShadow(light, floor);
    orbitAxis = new Vector3(0f, 0f, 1f);
    orbitAxis.Normalize();
    orbitDistance = 2f;
    orbitRotation = 0f;
    orbitSpin = 0f;
    orbitScale = .2f;
    base.Initialize();
}

protected override void LoadContent() {
    diamond = new VertexPositionColor[] {
        new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
        new VertexPositionColor(new Vector3(1, 0, 0), Color.Green),
        new VertexPositionColor(new Vector3(0, 1, 0), Color.Blue),
        new VertexPositionColor(new Vector3(0, 0, -1), Color.Red),
        new VertexPositionColor(new Vector3(0, -1, 0), Color.Green),
        new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
        new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
        new VertexPositionColor(new Vector3(0, -1, 0), Color.Green),
        new VertexPositionColor(new Vector3(0, 1, 0), Color.Red),
        new VertexPositionColor(new Vector3(-1, 0, 0), Color.Green),
        new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
        new VertexPositionColor(new Vector3(0, -1, 0), Color.Red),
        new VertexPositionColor(new Vector3(0, 0, -1), Color.Green),
        new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
    };
}

protected override void Update(GameTime gameTime) {
    KeyboardState keys = Keyboard.GetState();
    if (keys.IsKeyDown(Keys.Escape))
        this.Exit();
    orbitRotation += MathHelper.PiOver2 *
        (float)gameTime.ElapsedGameTime.TotalSeconds;
    orbitRotation = MathHelper.WrapAngle(orbitRotation);
    orbitSpin += MathHelper.TwoPi *
        (float)gameTime.ElapsedGameTime.TotalSeconds;
    orbitSpin = MathHelper.WrapAngle(orbitSpin);
    camera.Update(gameTime);
    base.Update(gameTime);
}

protected override void Draw(GameTime gameTime) {
    graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
    graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
        graphics.GraphicsDevice, VertexPositionColor.VertexElements);

    BasicEffect effect = new BasicEffect(graphics.GraphicsDevice, null);
    effect.VertexColorEnabled = true;
    effect.Projection = camera.Projection;
    effect.View = camera.View;
    effect.World = camera.World;

    effect.Begin();
    foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
        pass.Begin();
        effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
            PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
        pass.End();
    }
    effect.End();

    Matrix satellite = Matrix.Identity
        * Matrix.CreateScale(orbitScale)
        * Matrix.CreateRotationY(orbitSpin)
        * Matrix.CreateTranslation(0f, orbitDistance, 0f)
        * Matrix.CreateFromAxisAngle(orbitAxis, orbitRotation);

    effect.View = satellite * camera.View;
    effect.Begin();
    foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
        pass.Begin();
        effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
            PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
        pass.End();
    }
    effect.End();

    // Render Shadow Effects
    effect.EnableDefaultLighting();
    effect.VertexColorEnabled = false;
    effect.EmissiveColor = Color.Black.ToVector3();

    effect.View = shadow * camera.View;
    effect.Begin();
    foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
        pass.Begin();
        effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
            PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
        pass.End();
    }
    effect.End();

    effect.View = satellite * shadow * camera.View;
    effect.Begin();
    foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
        pass.Begin();
        effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
            PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
        pass.End();
    }
    effect.End();

    base.Draw(gameTime);
}
```

游戏的输出如图 6 所示：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_18_0.png)

图 6

该类有三个公共字段——Projection、View 和 World——用于游戏的 Draw 方法。游戏还需要在其自身的 Update 期间调用摄像机的 Update 方法。通常摄像机的 Update 调用放在最后，在所有其他游戏逻辑之后，以便摄像机可以更新到游戏的当前状态。

World 矩阵设置为 Matrix.Identity。Projection 矩阵使用 Matrix.CreatePerspectiveFieldOfView 设置，并定义摄像机的“镜头”。第一个参数建立视野，即描述摄像机镜头有多宽或多窄的角度。增大此值将显示更多的世界，并且在相同距离下，物体会显得更小。视野必须在零和 pi 之间，且不能正好为零或 pi。

第二个参数是视野的宽高比，定义为宽度除以高度。如果将其设置为与游戏窗口（或当前 ViewPort）相同的尺寸，则物体将不失真地显示。如果宽高比设置为高度和宽度实际比例以外的值，则物体在宽度或高度上会显得被拉伸或压缩。

最后两个参数建立近视平面和远视平面。位于这两个平面之间的物体将被渲染；不在其中的物体将被忽略。如果物体位于边界上，只有



视锥体之间的部分将被渲染。这些值描述了每个平面距离相机前方的距离，且必须为正数，远平面必须大于近平面。

与其在每次Update时创建一个被修改的View矩阵，我选择跟踪相机的一些变量——距离、旋转和仰角。将这些“成分”分开，使得在最后更改并“烘焙”View矩阵变得更容易。相机的旋转由左右方向键控制，上下方向键控制相机的距离或缩放。[Page Up]/[Page Down]键控制仰角，即绕X轴的旋转。

UpdateView方法使用Matrix.CreateLookAt方法创建最终的View矩阵，该方法需要三个向量来描述相机的方向。第一个向量是相机的位置，第二个向量是目标。它们共同确定了相机面向的方向。第三个向量描述了相机的上方向；更改此值会导致相机翻转或倒置。

在此示例中，相机以恒定的上方向看向中心，且仅位置在变化。烘焙位置的顺序很重要。如果你在仰角之前进行旋转，你将需要计算一个新的法向量来绕其旋转仰角，因为你将不再垂直于X轴。这可以做到，但将成分分开可以使数学保持简单，并允许你遵循ISROT规则。

如果你操作相机并将仰角旋转超过½（“顶部”点），场景将被翻转。实际发生的情况是，当仰角大于½时，pos.z值为负数，这会改变相机的上方向。然而，当相机位于负pos.z值时，你不希望更改上向量，因为这也可以通过旋转值实现。

我在开发IncaBlocks时遇到了这个确切问题。我不知道我的修复是否算作解决方案——我将仰角限制在小于½。这使得pos.z值仅通过旋转变化才能为负。有时值得问问，玩家是否真的需要以奇怪的方式移动相机！

## 在XNA中使用ref和out参数

将Transform矩阵应用于位置向量的代码，如果仔细研究可能会显得奇怪或不安全：

```
Vector3.Transform(ref pos, ref transform, out pos);
```

C#中的ref和out参数表示按引用传递参数，而不是默认的按值传递（请记住Vector和Matrix是结构体，而不是类）。由于pos向量既是输入值也是输出值，Vector3.Transform有可能在完成变换之前修改pos向量，导致结果不正确。然而，事实并非如此，XNA中的按引用方法允许使用同一变量作为输入和输出。

按引用传递允许对参数进行副本操作，并且在性能方面会更好。虽然你不应过分关注过早的性能优化，但在过程中采用良好实践也无妨。可以将此视为在知道将要连接大量字符串时，使用StringBuilder而不是原始字符串拼接。

## 跟随相机

虽然跟随相机实际上只是普通相机的一种变体，但在3D游戏中非常常见，因此值得在此提及。跟随相机是跟随游戏中另一个对象的相机，通常不直接处理来自玩家的输入。一个示例是第三人称射击游戏，其中相机位于玩家后方，并面向玩家观察的方向：

以下是一个跟随相机，它跟随前一个示例中的旋转菱形：

```
public class Camera {
    public Matrix Projection;
    public Matrix View;
    public Matrix World;

    Vector3 startPos;
    Vector3 startTarget;
    Vector3 startUp;

    public Camera() {
        World = Matrix.Identity;
        Projection = Matrix.CreatePerspectiveFieldOfView(
            MathHelper.PiOver2, 1f, 1f, 10f);

        startPos = new Vector3(1.5f, 1.5f, 1f);
        startTarget = new Vector3(-1f, -1f, -1f);
        startUp = Vector3.Up;
    }

    public void Update(float scale, float distance, float rotation,
        Vector3 axis) {
        Matrix transform = Matrix.Identity
            * Matrix.CreateScale(scale)
            * Matrix.CreateTranslation(0f, distance, 0f)
            * Matrix.CreateFromAxisAngle(axis, rotation);

        Vector3 pos = Vector3.Transform(startPos, transform);
        Vector3 tar = Vector3.Transform(startTarget, transform);
        Vector3 up = Vector3.Transform(startUp, transform);

        View = Matrix.CreateLookAt(pos, tar, up);
    }
}
```

完整的游戏代码可作为“3_Follow_Camera”项目的一部分，在示例解决方案中供下载。

游戏产生如图7所示的屏幕：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_21_0.png)

### 图7

此相机保留三个私有字段作为“成分”，用于描述相机相对于其跟随的对象应定位和面向的位置。如果使用来自3D设计程序的3D模型，这些向量通常作为特殊对象设置在模型数据中。View矩阵是通过将相同的矩阵变换应用于位置、目标和上向量（与目标对象相同）来创建的。确实，旋转菱形的Transform矩阵与相机变换几乎相同。

```
Matrix satellite = Matrix.Identity
    * Matrix.CreateScale(orbitScale)
    * Matrix.CreateRotationY(orbitSpin)
    * Matrix.CreateTranslation(0f, orbitDistance, 0f)
    * Matrix.CreateFromAxisAngle(orbitAxis, orbitRotation);
```

## 视口

许多游戏需要不止一个相机。多人游戏通常包含分屏选项，以支持两个或更多玩家在同一屏幕上。Inca Blocks在游戏过程中需要四个相机来显示棋盘、当前方块、可用方块以及玩家的Xbox Live头像。ViewPort结构旨在使这项任务变得轻而易举。

简单来说，ViewPort是游戏主窗口内的一个窗口。完整来说，它是3D体积投影到其上的渲染目标表面的尺寸。ViewPort由2D屏幕空间中的Height、Width、X和Y值定义。当GraphicsDevice设置为ViewPort时，所有3D渲染都在ViewPort的边界内进行，ViewPort外的任何对象都不会被渲染。

为了演示ViewPorts的实际应用，我修改了先前的场景，使其同时使用普通相机和跟随相机。在游戏的Initialize方法中，我添加了以下行来设置添加到GameMain类的视口：

```
graphics.PreferredBackBufferHeight = 450;
graphics.PreferredBackBufferWidth = 900;
graphics.ApplyChanges();

followCamera = new FollowCamera();
camera = new Camera();

viewLeft = new Viewport() {
    Height = 450,
    Width = 450,
    X = 0,
    Y = 0
};

viewRight = new Viewport() {
    Height = 450,
    Width = 450,
    X = 450,
    Y = 0
};

viewFull = graphics.GraphicsDevice.Viewport;
```

第一个更改是将屏幕宽度加倍，以便在屏幕上容纳两个ViewPort。然后，我为屏幕的左右两侧设置了两个相机和ViewPort。最后，我保存当前的ViewPort（即全屏），以便在帧之间清除屏幕时也可以引用它。

Draw方法现在使用这些相机和ViewPorts：

```
protected override void Draw(GameTime gameTime) {
    graphics.GraphicsDevice.Viewport = viewFull;
    graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
    graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
        graphics.GraphicsDevice, VertexPositionColor.VertexElements);

    graphics.GraphicsDevice.Viewport = viewLeft;
    DrawScene(camera);

    graphics.GraphicsDevice.Viewport = viewRight;
    DrawScene(followCamera);

    base.Draw(gameTime);
}
```





完整的游戏代码可作为示例解决方案的一部分供下载，属于“4_ViewPort”。

图8展示了视口的实际效果：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_23_0.png)

首先，设置 viewFull 视口，因此 Clear() 调用会清除整个屏幕。然后将 GraphicsDevice.ViewPort 设置为 viewLeft 视口，并使用基本相机绘制场景。该过程使用 viewRight 视口和 followCamera 重复。

## 包围锥体 (BoundingFrustum)

在讨论完相机之前，我想提一下 BoundingFrustum 类。锥体是一种3D金字塔形状，顶部是平坦的而不是尖顶，且金字塔的顶面和底面都是矩形。锥体可以描述相机看到的区域，你可以从 View 和 Projection 矩阵创建一个 BoundingFrustum：

```
BoundingFrustum b = new BoundingFrustum(cameraView * cameraProjection);
```

要查看3D对象是否在锥体内部或与其相交，请使用 BoundingFrustum.Contains() 和 Intersects() 方法。我在碰撞检测部分会更详细地讨论这些方法，但我想在这里提及它们，因为如果你需要知道玩家是否能看到某个对象，可以使用这些方法。

# 3D 模型

在迄今为止的所有示例中，我一直在代码中使用 VertexPositionColor 创建3D对象，并以 PrimitiveType.TriangleStrip 进行渲染。这对于快速实现很有用，但存在局限性。考虑定义菱形的代码：

```
diamond = new VertexPositionColor[] {
	new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
	new VertexPositionColor(new Vector3(-1, 0, 0), Color.Green),
	new VertexPositionColor(new Vector3(0, 1, 0), Color.Blue),
	new VertexPositionColor(new Vector3(0, 0, -1), Color.Red),
	new VertexPositionColor(new Vector3(0, 1, 0), Color.Green),
	new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
	new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
	new VertexPositionColor(new Vector3(0, 1, 0), Color.Green),
	new VertexPositionColor(new Vector3(0, -1, 0), Color.Red),
	new VertexPositionColor(new Vector3(-1, 0, 0), Color.Blue),
	new VertexPositionColor(new Vector3(0, -1, 0), Color.Red),
	new VertexPositionColor(new Vector3(0, 0, -1), Color.Green),
	new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
	new VertexPositionColor(new Vector3(0, -1, 0), Color.Red),
	new VertexPositionColor(new Vector3(0, 0, 1), Color.Green),
	new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
};
```

当使用 PrimitiveType.TriangleStrip 调用 GraphicsDevice.DrawUserPrimitives 时，数组会被读取为一系列重叠的三角形。元素 0、1 和 2 构成第一个三角形；元素 1、2 和 3 构成第二个；2、3 和 4 构成第三个；以此类推。另一种更冗长的形式是定义 PrimitiveType.TriangleList，其中元素 0、1 和 2 是第一个三角形；3、4 和 5 是第二个；6、7 和 8 是第三个；以此类推。这种形式还需要更多内存和更多时间来处理变换。

虽然代码中定义对象有很好的支持，但这会很快变得麻烦。仅为本示例创建菱形，我就需要用草稿纸。想象一下定义士兵、他的装备和步枪的代码，然后再添加将纹理映射到模型的代码。更好的解决方案是在3D建模程序中建模对象，然后在 XNA 中加载该模型。

## 建模程序和格式

有许多3D建模程序，从免费的（如 Blender）到昂贵的（如 3D Studio Max 和 Maya），每个许可证可能要几千美元。如果你加入 XNA Creators Club（撰写时年费为99美元），你可以使用 Autodesk 的 Softimage Mod Tool Pro。所有这些工具有一个共同点——学习曲线陡峭。如果你想创建3D模型，请计划花几周时间仅学习程序的工作原理。

文件格式的数量与建模工具一样多，甚至更多。XNA 内置支持 DirectX (.x) 和 Autodesk FBX (.fbx) 格式。其他格式也有示例，并且可以编写文件导入器，但刚开始时，最简单的方法是确保你的建模程序至少支持其中一种格式。

## 加载模型

让我们来看看如何在 XNA 中加载3D模型：

```
public class GameMain : Microsoft.Xna.Framework.Game {
    GraphicsDeviceManager graphics;
    Camera camera;
    Model robot;

    public GameMain() {
        graphics = new GraphicsDeviceManager(this);
    }

    protected override void Initialize() {
        graphics.PreferredBackBufferHeight = 450;
        graphics.PreferredBackBufferWidth = 450;
        graphics.ApplyChanges();

        camera = new Camera();
        Content.RootDirectory = "Content";

        base.Initialize();
    }

    protected override void LoadContent() {
        robot = Content.Load<Model>("Robot");
    }

    protected override void Update(GameTime gameTime) {
        KeyboardState keys = Keyboard.GetState();

        if (keys.IsKeyDown(Keys.Escape))
            this.Exit();

        camera.Update(gameTime);
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime) {
        graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
        graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
            graphics.GraphicsDevice, VertexPositionColor.VertexElements);

        foreach (BasicEffect effect in robot.Meshes["Robot"].Effects) {
            effect.EnableDefaultLighting();
            effect.EmissiveColor = Color.White.ToVector3();
            effect.View = camera.View;
            effect.Projection = camera.Projection;
            effect.World = robot.Bones["Robot"].Transform * camera.World;
        }
        robot.Meshes["Robot"].Draw();
        base.Draw(gameTime);
    }
}
```

完整的游戏代码可作为示例解决方案的一部分供下载，属于“5_LoadModel”项目。

图9展示了在 XNA 中加载的机器人模型：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_26_0.png)

第一个新内容是设置 Content.RootDirectory 属性。这告诉 XNA 模型数据存储在磁盘上的哪个位置。此文件夹作为 XNA Game 项目中的 Content 项目加载，它在运行时将模型、纹理和音乐数据编译为 XNA 可用的格式。我的游戏派生自的 Microsoft.Xna.Framework.Game 类通过 Content 属性提供一个 ContentManager 实例。

创建新的 XNA 项目时，会自动创建并设置一个名为 Content 的子文件夹中的 Content 项目。根据需要可以添加更多 Content 项目，并且在运行时可以创建多个 ContentManager 实例。确实，在较大的游戏中这是必需的，因为从 ContentManager 加载的内容会保留在内存中，直到调用 ContentManager.Unload()。XNA Framework 会卸载 Game.Content 实例加载的任何内容；任何其他 ContentManager 实例应通过重写 Game.UnloadContent() 方法显式卸载。

在 LoadContent 中，调用 Content.Load<Model>("Robot") 将模型加载到内存中。XNA 中的 Model 类在 Model.Draw() 方法中封装了在屏幕上绘制模型的步骤，但在调用此方法之前应配置 BasicEffect 着色器。

Model 可以包含多个3D对象，这些对象存储在 Meshes 属性中。网格的名称在3D建模工具中设置。Meshes 还包含一个名为 Bones 的集合，它不仅包含动画数据，还包含将3D建模工具的世界矩阵映射到 XNA 世界矩阵的变换信息。此变换存储在一个与 Mesh 同名的 Bone 中，也可以使用 Mesh.ParentBone 属性访问。

Bones 还可用于存储关于模型的特殊信息。在示例模型中，我包含了两个名为 CameraPosition 和 CameraTarget 的特殊骨骼，它们包含构建机器人后方跟随相机所需的信息。以下代码展示了使用这些骨骼构建视图矩阵：

```
view = Matrix.CreateLookAt(
    Vector3.Transform(Vector3.Zero, robot.Bones["CameraPosition"].Transform),
    Vector3.Transform(Vector3.Zero, robot.Bones["CameraTarget"].Transform),
    robot.Bones["CameraPosition"].Transform.Up
);
```

完整的游戏代码可作为示例解决方案的一部分供下载，属于“6_Model_Camera”项目。

图10展示了模型数据中定义的第三人称跟随相机：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_27_0.png)

图10

由于机器人没有移动，我可以将起始位置硬编码为 (0, 0, 0)。在机器人会移动的游戏中，Vector3.Zero 将替换其当前位置。





## 模型加载陷阱

在 XNA 中让模型正确加载和渲染看似简单，但很快就会变成噩梦。以下是一些调试模型的技巧：

- 将 BasicEffect.EmissiveColor 设置为 White — 默认情况下，自发光颜色（物体反射的颜色）为黑色，这可能会隐藏纹理。
- 在将模型导入 XNA 之前进行三角化 — 所有 3D 图形在显示到显示器之前都会变成三角形，但大多数 3D 建模工具为了节省空间会存储复杂多边形，留给 XNA 来计算三角形，这可能导致模型出现“空洞”。最好使用 3D 建模工具中的三角化功能，以确保完整的三角形包含在模型数据中。
- 将 GraphicsDevice.RenderState.FillMode 设置为 WireFrame — 此属性可设置为 WireFrame，使 3D 对象仅以线框形式渲染，在追踪模型错误时很有用。
- 将模型纹理的生成操作设置为 None — 默认情况下，向内容项目添加图像时，文件的生成类型设置为 Compile，这会导致同一文件被重复处理。对于由模型引用的图像，将此项更改为 None 可以节省生成时间和空间。

# 碰撞检测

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

## 骨骼动画

在之前的示例中，我使用了所谓的 *刚体动画*。在刚体动画中，整个对象都会被动画化。如果我只想动画化手臂，我需要将手臂作为一个单独的网格，其中包含将其移动到正确位置所需的信息。在完整的游戏中，任何时候可能都有数百个网格，这很难跟踪。此外，如果我想变形网格，例如让圣诞老人的肚子颤抖，我需要了解网格内顶点的构成。骨骼动画可以解决这个问题。

正如名称所暗示，*骨骼动画* 修改附加到网格上的骨骼。骨骼由骨骼组成，每个顶点都包含一个权重值，该值决定顶点位置由每个骨骼的位置决定的程度。XNA Model 类不支持骨骼动画，但 XNA Framework 提供了添加此支持并在游戏中使用骨骼动画所需的一切。

> **这里有龙**
> 
> 使用 3D 文件格式的高级功能需要一点黑魔法和运气。即使是相同格式的相同模型，在不同的 3D 图形建模工具中也会有所不同。这些工具臭名昭著地会在奇怪的位置添加额外的变换信息。有时可以返回 3D 建模工具并删除不需要的变换；其他时候，则需要在 XNA 中查找并应用变换。
> 
> 我建议确定单一的 3D 建模工具，然后制作几个测试模型，以解决工具与 XNA 之间的任何问题，再深入模型创建。XNA 创作者俱乐部论坛位于 [http://creators.xna.com](http://creators.xna.com)，是了解特定工具和格式特性的绝佳来源。
> 
> 以下示例是在 Autodesk 的 Softimage Mod Tool Pro 中构建并导出为 FBX 的。

## 扩展内容管道

在将骨骼数据用于模型之前，需要从文件中提取数据并将其放入自定义对象中。流程概述如下：首先，提取骨骼数据，然后用自定义着色器替换不支持骨骼动画的默认 `BasicEffect` 着色器。这是通过内容管道处理器项目完成的，并创建了一个内容库项目来定义骨骼动画的数据结构。库项目由游戏项目和处理器项目共享。处理器项目从游戏的内容项目引用。理论就讲这些——现在付诸实践！





第一步是创建内容处理器来提取骨骼并添加自定义着色器。内容处理器在 Visual Studio 编译游戏内容时在构建时被调用，不参与游戏运行时。XNA 在“添加新项目”对话框中为处理器项目提供了模板，位于 Visual C#\XNA Game Studio 3.1\内容管道扩展库下。我为机器人模型创建了一个示例处理器：

```
[ContentProcessor(DisplayName = "AnimatedModel - XNA 3D Primer")]
public class AnimatedModelProcessor : ModelProcessor {
    public override ModelContent Process(NodeContent input,
        ContentProcessorContext context) {
        BoneContent skel = MeshHelper.FindSkeleton(input);
        IList<BoneContent> bones = MeshHelper.FlattenSkeleton(skel);

        MeshAnimationInfo ani = new MeshAnimationInfo();
        foreach (BoneContent bone in bones) {
            ani.BonesNames.Add(bone.Name, bones.IndexOf(bone));
            ani.BoneParent.Add(bones.IndexOf(bone), Parent as BoneContent);
            ani.BoneTransforms.Add(bone.Transform);
            ani.TransformsAbsolute.Add(Matrix.Invert(bone.AbsoluteTransform));
        }

        ModelContent model = base.Process(input, context);
        model.Tag = ani;

        return model;
    }

    protected override MaterialContent ConvertMaterial(MaterialContent material,
        ContentProcessorContext context) {
        String effectFile = Path.GetFullPath("Animation.fx");
        EffectMaterialContent effectMaterial = new EffectMaterialContent();
        effectMaterial.Effect = new ExternalReference<EffectContent>(effectFile);

        foreach (var texture in material.Textures)
            effectMaterial.Textures.Add(texture.Key, texture.Value);

        return base.ConvertMaterial(effectMaterial, context);
    }
}
```

完整的游戏代码可作为“XNA_3D_Primer_PipelineProcessors”项目的一部分，在示例解决方案中供下载。

ContentProcessor 特性将此类标识为内容处理器。由于我只想扩展默认模型处理，因此此类继承 XNA 的 ModelProcessor 类。ModelProcessor 类是前几节中处理我们机器人模型的类。

MeshHelper.FindSkeleton 查找附加到正在处理的网格的骨骼的根骨骼。使用 MeshHelper.FlattenSkeleton 加载包含根骨骼在内的所有骨骼列表。找到所有骨骼后，骨骼和骨骼的数据将复制到自定义类 MeshAnimationInfo 中，该类定义在内容库项目 XNA_3D_Primer_Pipeline.Content 项目中。

每个骨骼需要四个信息。第一个只是名称到索引的映射。在机器人模型中，骨骼被赋予 Head、RightShoulder 和 RightArm 等名称，以便轻松查找和操作所需的骨骼。接下来，创建一个将每个骨骼映射到其父骨骼的列表。如果对骨骼应用变换（例如移动 RightShoulder），则相同的变换需要应用到子骨骼（在此例中为 RightArm）。虽然骨骼在逻辑上是连接的，但 XNA 不强制执行任何关于骨骼如何相互作用的规则；这是开发者的工作。

保存的最后两个项目是变换。第一个是骨骼变换，它告诉你骨骼如何从中心移动到其正确位置。了解骨骼的中心对于应用变换很重要。看看你自己的手臂，想象一下如果它从手腕而不是肘部旋转。如果你想在马戏团找工作，这会非常方便，但在所有其他情况下都会是个问题！另一个变换是骨骼 AbsoluteTransform 的逆变换。AbsoluteTransform 包括骨骼从中心的变换，加上任何父骨骼变换。通过将此变换的逆变换应用到骨骼，我们可以“撤销”任何变换，并轻松添加自定义变换。如果没有这一步就应用自定义变换，将违反 ISROT 规则，事物不会出现在预期的位置。

骨骼数据存储在 Model.Tag 属性中，该属性为 object 类型，旨在保存自定义数据。XNA 框架不会对该属性做任何处理，只会随模型一起存储和加载它。

AnimatedModelProcessor 中的第二个方法 ConvertMaterial，用名为 Animation.fx 的自定义着色器替换了 BasicEffect 默认着色器。这里没有什么激动人心的事情，只是一个循环，将纹理数据复制到新效果中。

## 运行时操作骨骼

以下是使用内容处理器加载的骨骼数据，将 [W] 和 [S] 键设置为移动机器人手臂的示例：

```
protected override void LoadContent() {
    robot = Content.Load<Model>("Robot");
    robotAni = robot.Tag as MeshAnimationInfo;
    robotTransforms = new Matrix[robotAni.BoneTransforms.Count];
}

protected override void Update(GameTime gameTime) {
    KeyboardState keys = Keyboard.GetState();

    float eTime = (float)gameTime.ElapsedGameTime.TotalSeconds;

    if (keys.IsKeyDown(Keys.Escape))
        this.Exit();

    else if (keys.IsKeyDown(Keys.S))
        armAngle += 1f * eTime;

    else if (keys.IsKeyDown(Keys.W))
        armAngle -= eTime;

    armAngle = MathHelper.Clamp(armAngle, -1 * MathHelper.PiOver2, 0f);

    robotAni.BoneTransforms.CopyTo(robotTransforms);

    robotTransforms[robotAni.BoneNames["RightArm"]] =
        Matrix.CreateRotationY(armAngle)
        * robotTransforms[robotAni.BoneNames["RightArm"]];

    robotTransforms[robotAni.BoneNames["LeftArm"]] =
        Matrix.CreateRotationY(armAngle)
        * robotTransforms[robotAni.BoneNames["LeftArm"]];

    robotTransforms[robotAni.BoneNames["LeftShoulder"]] =
        Matrix.CreateRotationX(armAngle)
        * robotTransforms[robotAni.BoneNames["LeftShoulder"]];

    for (int i = 1; i < robotTransforms.Length; i++)
    {
        robotTransforms[i] = robotTransforms[i]
            * robotTransforms[robotAni.BoneParent[i]];
    }

    for (int i = 0; i < robotTransforms.Length; i++)
        robotTransforms[i] = robotAni.InverseBoneTransforms[i]
        * robotTransforms[i];

    camera.Update(gameTime);
    base.Update(gameTime);
}
protected override void Draw(GameTime gameTime)
{
    graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
    graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
        graphics.GraphicsDevice, VertexPositionColor.VertexElements);

    foreach (Effect effect in robot.Meshes["Robot"].Effects)
    {
        effect.Parameters["Bones"].SetValue(robotTransforms);
        effect.Parameters["View"].SetValue(camera.View);
        effect.Parameters["Projection"].SetValue(camera.Projection);
        effect.Parameters["World"].SetValue(robot.Bones["Robot"].Transform
            * camera.World);
    }

    robot.Meshes["Robot"].Draw();

    base.Draw(gameTime);
}
```

完整的游戏代码可作为“8_Animation”项目的一部分，在示例解决方案中供下载。

图 11 显示了动画机器人模型，不过我建议运行示例代码来查看动画效果：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_34_0.png)

### 图 11

在 LoadContent 中，自定义 MeshAnimationInfo 类被提取出来，并初始化了 Matrix 数组 robotTransforms 以保存骨骼操作变换。需要注意的是，骨骼中的骨骼并非 Model.Bones 数组中的所有骨骼，并且与那里的副本具有不同的索引。骨骼中的骨骼是影响机器人网格的骨骼，其索引与着色器使用的顶点骨骼权重数据匹配。

骨骼操作逻辑在 Update 方法中，位于输入处理代码之后。第一步是使用 BoneTransforms.CopyTo() 方法用默认骨骼变换初始化 robotTransforms 数组。然后，先应用自定义变换，再应用骨骼的变换来创建自定义变换（顺序在这里很关键）。接下来，将所有骨骼变换与其父骨骼变换组合。（注意循环从 1 开始——第一个骨骼是根骨骼，没有父骨骼。）最后，我们需要确保使用反向绝对变换列表在正确的中心点应用变换（同样，顺序很关键）。可以将最后一步视为将骨骼移回中心，然后移动到新位置。

在 Draw 方法中，最终的 robotTransforms 列表通过 Bones 参数传递给自定义着色器。由于不再使用 BasicEffect，因此设置 World、View 和 Projection 必须通过 Parameters 集合上的 SetValue 调用来完成。此方法也适用于 BasicEffect，属性仅作为便利提供。

着色器包含根据变换列表和每个顶点的骨骼权重数据调整每个顶点的代码。Animation.fx 着色器的代码使用高级着色器语言 (HLSL) 编写，这是一种类 C 语言，用于轻松创建自定义着色器。全面介绍 HLSL 超出了本 Wrox Bloc 的范围，但我将介绍骨骼动画所需的要点：

```
float4x4 World;
float4x4 View;
float4x4 Projection;
```





```
texture Texture;

// Shader spec 2.0 allows for a max of 59 bones
#define MaxBones 59
float4x4 Bones[MaxBones];

sampler TexSampler = sampler_state
{
    Texture = (Texture);
};

float3 LightDirection1 = normalize(float3(1, 1, 2));
float3 LightDirection2 = normalize(float3(1, 1, -2));
float3 LightColor = float3(1, 1, 1);

struct VertexShaderInput
{
    float4 Position : POSITION0;
    float3 Normal : NORMAL0;
    float2 TextureCoord : TEXCOORD0;
    float4 BoneIndex : BLENDINDICES0;
    float4 BoneWeight : BLENDWEIGHT0;
};

struct VertexShaderOutput
{
    float4 Position : POSITION0;
    float2 TextureCoord : TEXCOORD0;
    float3 Light1 : COLOR0;
    float3 Light2 : COLOR1;
};

VertexShaderOutput VertexShaderFunction(VertexShaderInput input)
{
    VertexShaderOutput output;

    output.TextureCoord = input.TextureCoord;

    float4x4 boneTransform = 0;
    boneTransform += Bones[input.BoneIndex.x] * input.BoneWeight.x;
    boneTransform += Bones[input.BoneIndex.y] * input.BoneWeight.y;
    boneTransform += Bones[input.BoneIndex.z] * input.BoneWeight.z;
    boneTransform += Bones[input.BoneIndex.w] * input.BoneWeight.w;

    float4 bonePosition = mul(input.Position, boneTransform);
    float4 worldPosition = mul(bonePosition, World);
    float4 viewPosition = mul(worldPosition, View);
    output.Position = mul(viewPosition, Projection);

    float3 normal = normalize(mul(input.Normal, boneTransform));
    output.Light1 = max(dot(normal, LightDirection1), 0) * LightColor;
    output.Light2 = max(dot(normal, LightDirection2), 0) * LightColor;

    return output;
}

}
float4 PixelShaderFunction(VertexShaderOutput input) : COLOR0
{
    float4 color = tex2D(TexSampler, input.TextureCoord);
    color.rgb *= (input.Light1 + input.Light2);
    return color;
}

technique Technique1
{
    pass Pass1
    {
        VertexShader = compile vs_2_0 VertexShaderFunction();
        PixelShader = compile ps_2_0 PixelShaderFunction();
    }
}
```

在HLSL中，许多事情在遵循约定时会自动发生。第一个例子出现在文件顶部：变量World、View、Projection、Bones和Texture会变成参数，因为它们是全局定义的。LightDirection1、LightDirection2和LightColor也是参数，并且已为它们分配了默认值。

两个结构体定义了传递给顶点着色器和像素着色器的数据——VertexShaderInput和VertexShaderOutput。这些结构体可以命名为任何名称，结构体中的字段也可以命名为任何名称。然而，冒号后面的部分由HLSL规范控制（在此例中为2.0，即Xbox 360支持的最高版本）。冒号后面的名称将顶点数据映射到着色器中用作输入和输出数据的结构体。

第一个着色器是顶点着色器，将为网格中的每个顶点调用。顶点着色器的主要工作是确定顶点的最终位置。由于顶点着色器中所做的任何操作都不会改变纹理坐标，这些坐标会被原样复制。然后创建一个矩阵（矩阵实际上是一组由4行4列组成的16个数字，在HLSL中可以表示为float4x4）。这个矩阵是通过将X、Y、Z和W分量乘以它们的权重值来创建的，这些权重值范围从零到一。

在这个着色器中，我只检查控制顶点的第一个骨骼，但一个顶点可能由两个或更多骨骼控制。考虑一下你手肘处的皮肤；位置由你的上臂骨（肱骨）和两个前臂骨（桡骨和尺骨）决定。要在着色器中处理多个骨骼，为每个额外的骨骼添加一个BLENDINDICESX和一个BLENDWEIGHTX（将X替换为骨骼的索引），然后创建一个组合变换。

接下来的几行使用HLSL的mul函数将矩阵相乘，得到最终变换后的位置。秘密揭晓了：World、View和Projection矩阵只是为了方便而设计的抽象——在着色器级别，它们被合并为一个矩阵。

最后一项任务是改变法线向量（回顾一下，法线向量是垂直于顶点所在平面表面的向量），然后使用变换后的法线来计算光照如何影响输出颜色。光照强度由光照方向与法线的点积决定。如果光照与法线平行，该值将为1，光照将处于全强度；如果光照垂直，则无效果（点积将为零）；如果光照在“法线平面下方”，max HLSL函数会将负点积结果设为零，光照将无效果。

像素着色器从顶点着色器结束的地方继续，并为每个发送到屏幕的像素调用。纹理数据使用文件顶部设置的TexSampler和纹理坐标，通过tex2D HLSL方法读取。纹理坐标是介于零和一之间的一对数字，每个顶点通常称为U和V，V映射到2D图像文件的X和Y坐标，并指定纹理如何“包裹”3D模型。像素着色器对纹理像素颜色所做的唯一更改是应用光照颜色。

着色器的最后一部分定义了着色器函数的名称以及这些函数支持的HLSL版本。一个着色器可以有多个通道，因此一个通道的结果可以链接到下一个通道。一个着色器也可以有多个技术，这使得将通道分组并从XNA/C#端调用它们变得简单。

## 使用模型动画

我知道上一节可能会让你感到头晕，但如果你通读几遍，你就离在游戏中使用3D建模工具中创建的动画时间轴只差一点点调整了！这是需要处理的大量信息，所以如果需要读几遍才能“明白”，请不要难过——我花了一个月才达到那个阶段，这也是我撰写这本Wrox Blox的动机。

时间轴动画是一组关键帧和骨骼变换。在每个关键帧中，一组索引变换描述了该帧的骨骼骨骼变换。这些变换的应用方式与前一个示例中应用的变换完全相同。对上一个示例的第一个调整是从模型数据中获取关键帧列表。添加到内容管道处理器中的以下代码提取关键帧并将其添加到MeshAnimationInfo：

```
foreach (var timeline in skel.Animations) {
    foreach (var bone in timeline.Value.Channels) {
        Int32 boneIdx = ani.BoneNames[bone.Key];
        foreach (var frame in bone.Value) {
            if (!ani.Timelines.ContainsKey(timeline.Key))
                ani.Timelines[timeline.Key] = new List<AnimationFrame>();
            if (ani.Timelines[timeline.Key].Count - 1
                < bone.Value.IndexOf(frame))
                ani.Timelines[timeline.Key].Add(
                    new AnimationFrame() { Time = frame.Time });
            ani.Timelines[timeline.Key][bone.Value.IndexOf(frame)].
                BoneTransforms[boneIdx] = frame.Transform;
        }
    }
}
```

要理解这个示例，首先了解动画数据的存储方式很有帮助。在模型数据中，骨骼的Animation属性包含一个时间轴列表。一个时间轴具有一个Channels列表，即动画中受影响的骨骼。每个骨骼都保存着该骨骼参与的帧列表。

我发现这种层次结构令人困惑且容易出错，因此我将数据复制到一个新的时间轴、帧和骨骼变换层次结构中。我也发现使用帧号的整数索引比使用帧的Time属性（它是TimeSpan）更容易。使用帧号，我可以跳转到特定帧，但使用TimeSpan作为索引，我需要遍历每个键，查看键是否大于我正在搜索的值，如果是，则使用前一个键作为索引值。

帧号索引还解决了我在加载模型时遇到的几个帧问题。第一个是Autodesk的Softimage Mod Tool Pro，它忽略每秒帧数设置，始终以60帧每秒导出，这可能不是动画预期的值。第二个问题是Mod Tool Pro在FBX文件中只支持一个时间轴。要拥有多个动画，我为每个动画使用一个帧范围。“Walk”可能是帧0到50，“Jump”是帧100到150，“Duck”是帧200到220。使用帧号索引使这两个问题都易于解决。

要在机器人模型中使用动画，将以下代码添加到Update方法中：

```
protected override void Update(GameTime gameTime) {
    KeyboardState keys = Keyboard.GetState();

    float eTime = (float)gameTime.ElapsedGameTime.TotalSeconds;
    frame += eTime * 30; // 30 FPS animation rate
    frame = Math.Floor(frame) > robotAnim.Timelines["Take 001"].Count ? 0 : frame;

    if (keys.IsKeyDown(Keys.Escape))
        this.Exit();
    else if (keys.IsKeyDown(Keys.S))
        armAngle += e * eTime;
    else if (keys.IsKeyDown(Keys.W))
        armAngle -= e * eTime;

    armAngle = MathHelper.Clamp(armAngle, -1 * MathHelper.PiOver2, 0f);

    robotAnim.BoneTransforms.CopyTo(robotTransforms);
    foreach (var trans in
        robotAnim.Timelines["Take 001"][(int)frame].BoneTransforms)
        robotTransforms[trans.Key] = trans.Value;

    robotTransforms[robotAnim.BoneNames["RightArm"]] =
    Matrix.CreateRotationY(armAngle)
    * robotTransforms[robotAnim.BoneNames["RightArm"]];

    robotTransforms[robotAnim.BoneNames["LeftArm"]] =
    Matrix.CreateRotationY(armAngle)
    * robotTransforms[robotAnim.BoneNames["LeftArm"]];

    robotTransforms[robotAnim.BoneNames["LeftShoulder"]] =
    Matrix.CreateRotationY(armAngle)
    * robotTransforms[robotAnim.BoneNames["LeftShoulder"]];

    for (int i = 1; i < robotTransforms.Length; i++)
    {
        robotTransforms[i] = robotTransforms[i]
        * robotTransforms[robotAnim.BoneParent[i]];
    }

    for (int i = 0; i < robotTransforms.Length; i++)
}
```





```
robotTransforms[i] = robotAni.InverseBoneTransforms[i] * robotTransforms[i];

camera.Update(gameTime);
base.Update(gameTime);
}
```

完整的游戏代码可作为“9_Timeline_Animation”项目的一部分，从示例解决方案中下载。

图 12 展示了混合动画，但只需运行示例即可看到模型运行：

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_39_0.png)

图 12

当前帧通过将经过秒数乘以帧率并向下取整结果来计算。如果帧超出了时间线的结束，动画将通过从第零帧开始来循环。

加载基础骨骼变换后，我替换当前帧中列出的变换（并非所有骨骼都可能在当前帧中）。其余代码与之前相同。[W] 和 [S] 键与之前一样工作，展示了如何将动画混合到最终结果中。

这完成了 Wrox Blox，我希望它已为您打下 3D XNA 编程的坚实基础。如果您深入 3D 游戏开发，您可能会想要使用能够处理物理、光照、动画等的游戏引擎。虽然您将在更高的抽象级别工作，但此处涵盖的基础知识保持不变，您对基础知识的理解将使使用游戏引擎更加容易。

当您准备好了解更多关于使用 XNA 进行 3D 游戏编程的内容时，我强烈建议加入 http://creators.xna.com 的论坛。这些论坛是新手游戏程序员提问的绝佳场所。

# 关于 Michael C. Neel

Michael C. Neel 是一位居住在田纳西州诺克斯维尔的软件开发人员。http://ViNull.com 是 Michael 的个人网站，他还与其他几位 .NET 开发人员在 http://Delvicio.us 上撰写博客。Michael 经常就 .NET 和一般软件开发表演讲，曾在田纳西州、乔治亚州、阿拉巴马州、密西西比州、路易斯安那州、肯塔基州、俄亥俄州、北卡罗来纳州、弗吉尼亚州、马里兰州和印第安纳州的会议和用户组上演讲。Michael 是 2009 年和 2009 年的 Microsoft MVP ASP.NET 奖获得者。（这不是个错误：他两次获得了 2009 年 MVP 奖——他很特别。）

Michael 是东田纳西 .NET 用户组的创始董事会成员，并组织每年的 CodeStock 会议，这是东田纳西最大的软件开发者会议。有关 CodeStock 的更多信息可在 http://codestock.org 上找到。

2009 年，Michael 共同创立了 FunWorks, LLC，以开展我们都有但常常忽略的想法。Michael 的许多想法都与游戏相关，2009 年 10 月，FunWorks 使用 XNA 将 IncaBlocks 发布到 Xbox Live Indie Games。FunWorks 团队制作一个名为 "Feel the Func" 的每周播客，讨论软件开发、平面设计和技术初创公司。RSS 源和往期节目可在 http://feelthefunc.com 上找到。

Michael 有两位出色的女儿，Rachel 和 Hannah，并与 Cicelie 同住，她会根据需要吹捧并挫伤他的自尊心。

# XNA® 3D Primer

出版者
Wiley 出版公司
10475 Crosspoint 大道
印第安纳波利斯，IN 46256
www.wiley.com

版权 © 2010 由 Wiley 出版公司，印第安纳州印第安纳波利斯所有
ISBN: 978-0-470-59693-7

未经出版者事先书面许可，或通过向版权清算中心（Copyright Clearance Center, 222 Rosewood Drive, Danvers, MA 01923, (978) 750-8400, 传真 (978) 646-8600）支付适当的每份复制费获得授权，否则不得以任何形式或之任何手段（电子、机械、复印、录音、扫描或其他）复制、存储在检索系统中或传播本出版物的任何部分，除非 1976 年美国版权法第 107 或 108 节允许。向出版者申请许可的请求应寄至 Permissions Department, John Wiley & Sons, Inc., 111 River Street, Hoboken, NJ 07030, (201) 748-6011, 传真 (201) 748-6008，或在线访问 http://www.wiley.com/go/permissions。

## 责任限制/免责声明

出版者和作者对本作品内容的准确性或完整性不作任何陈述或担保，并明确否认所有担保，包括但不限于对特定用途适销性的担保。销售或促销材料不得创建或延伸任何担保。此处包含的建议和策略可能不适合每种情况。出售本作品时，默认出版者不提供法律、会计或其他专业服务。如果需要专业协助，应寻求合格专业人士的服务。出版者和作者均不对由此产生的损害负责。本作品中引用的组织或网站作为参考和/或潜在的进一步信息来源，并不意味着作者或出版者认可该组织或网站可能提供的信息或其提出的建议。此外，读者应注意，本作品中列出的互联网网站在撰写本作品和阅读本作品之间可能已更改或消失。

有关我们其他产品和服务的一般信息，请在美国境内联系我们的客户关怀部，电话 (877) 762-2974，美国境外电话 (317) 572-3993，或传真 (317) 572-4002。

## 商标

Wiley、Wiley 徽标、Wrox、Wrox 徽标、Wrox Programmer to Programmer 及相关商业外观是 John Wiley & Sons, Inc. 及/或其附属公司在美国和其他国家的商标或注册商标，未经书面许可不得使用。XNA 是 Microsoft Corporation 的注册商标。所有其他商标均为其各自所有者的财产。Wiley 出版公司与本 Wrox Blox 中提及的任何产品或供应商均无关联。

此 PDF 应使用 Acrobat Reader 6.0 及更高版本、Acrobat Professional 6.0 及更高版本或 Adobe Digital Editions 查看。Wiley Wrox Blox 的使用权限。您从此网站购买的任何 Wiley Wrox Blox 都将附带某些限制，这些限制允许 Wiley 保护其产品的版权。购买并下载此书名后，您：

- 有权进行三次下载
- 有权为自己使用制作文件的备份副本
- 有权为自己使用打印 Wrox Blox
- 有权在 Wrox Blox 文件中为自己使用制作注释和评论
- 不得将 Wrox Blox 借出、出售或赠送给其他用户
- 不得将 Wrox Blox 文件放置在网络或任何文件共享服务上，供除您自己以外的任何人使用，或
- 不得允许除您自己以外的任何人访问它
- 不得除上述允许的情况外复制 Wrox Blox 文件
- 未经 Wiley 事先许可，不得以任何方式复制、重新分发或修改 Wrox Blox 内容的任何部分

如果您对这些限制有任何疑问，可以在周一至周五上午 8 点至下午 5 点（EST）通过 (877) 762-2974 联系客户关怀。如果您有与技术支持相关的问题，请仅限美国境内致电 800-762-2974，或国际致电 317-572-3994，时间为周一至周五上午 8 点至下午 8 点（EST）

| 副出版人 | 复制编辑 | 制作经理 |
|---|---|---|
| Jim Minatel | Cate Caffrey | Tim Tate |
| 项目编辑 | 编辑总监 | 副总裁兼执行集团出版人 |
| Kristin Vorce | Robyn B. Siesky | Richard Swadley |
| 技术编辑 | 编辑经理 | 副总裁兼执行出版人 |
| Chris G. Williams | Mary Beth Wakefield | Barry Pruett |
| 高级制作编辑 | 市场经理 | 校对员 |
| Debra Banninger | David Mayhew | Nancy Carrasco |

