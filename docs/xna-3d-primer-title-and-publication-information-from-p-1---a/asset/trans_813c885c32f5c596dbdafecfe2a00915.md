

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

