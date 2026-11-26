

## Answers

- 1. 因为没有半径因子，精灵将在恒星中心附近旋转。半径会将行星移离中心，远离中心。请记住，正弦和余弦返回非常小的值——例如，0.8314。

- 2. 30 像素

- 3. 速度

## Exercises

本小时包含五个行星位图，但太阳系演示仅绘制其中四个行星。修改程序，使其能够绘制所有五个独特的行星，方法是在其他行星轨道之外的外层轨道上添加第五个行星。

本页故意留空

## More Sprite Transforms: Rotation and Scaling

更多精灵变换：旋转与缩放

What You'll Learn in This Hour:

本小时你将学到：

- Rotating a sprite
- Scaling a sprite

- 旋转精灵
- 缩放精灵

This hour continues the discussion of sprite transforms started in the preceding hour. We learned that a transform involves changing the properties of a game object so that it is altered in some way. In the context of graphics programming, a transform can be translation (movement), rotation, scaling, or any combination of the three. We also learned the difference between image rotation and position rotation, to prepare for this hour. Now we go beyond basic translation into the more complex transforms of rotation and scaling. The basic tenets of this hour (rotation and scaling) lead to very interesting, useful concepts, such as pointing toward a certain direction, and firing bullets, missiles, or other projectiles with the same angle as the ship or airplane that fired them. These are real, actual, applied techniques that you can use right away in your own games!

本小时延续了上一小时开始的精灵变换讨论。我们了解到，变换涉及更改游戏对象的属性，使其以某种方式发生改变。在图形编程的上下文中，变换可以是平移（移动）、旋转、缩放，或三者的任何组合。我们还学习了图像旋转与位置旋转之间的区别，为本小时做准备。现在我们将超越基本平移，进入更复杂的旋转和缩放变换。本小时的基本原理（旋转和缩放）引出了非常有趣且有用的概念，例如指向某个方向，以及以与发射子弹、导弹或其他弹药的飞船或飞机相同的角度发射它们。这些是真实、实际、可应用的技术，你可以立即在自己的游戏中使用！

### Rotating a Sprite

### 旋转精灵

XNA performs sprite rotation for us. That, in a nutshell, is the gist of this section on the subject. Digging into the trigonometry reveals that rotation calculations are in relation to the origin of the coordinate system at (0,0). It is possible to rotate a sprite the “hard way” by rotating each pixel of the sprite using the trigonometry functions sine() and cosine() (the way they were used in the previous hour to rotate planets around the sun in the Solar System Demo. The same basic principle is used to rotate a sprite, but it is done very quickly in XNA thanks to a very fast SpriteBatch.Draw() method that can handle rotation like a cinch.

XNA 为我们执行精灵旋转。简而言之，这就是本节关于该主题的要点。深入三角学会发现，旋转计算是相对于坐标系原点 (0,0) 进行的。可以通过使用三角函数 sine() 和 cosine() 旋转精灵的每个像素，以“困难的方式”旋转精灵（就像在上一小时中用于在太阳系演示中围绕太阳旋转行星的方式）。旋转精灵使用相同的基本原理，但在 XNA 中，这要归功于非常快速的 SpriteBatch.Draw() 方法，可以轻松处理旋转，因此执行得非常快。

> Since we have full control over how fast a sprite can rotate or revolve in a scene (such as the planets in the Solar System Demo), it is possible to use rotation with just partial circles to give a sprite complex movements by linking arclike movements together in interesting ways.

> 由于我们可以完全控制精灵在场景中旋转或公转的速度（例如太阳系演示中的行星），因此可以使用仅包含部分圆的旋转，通过以有趣的方式将弧形运动链接在一起，为精灵赋予复杂的运动。

### Rotation Angles

### 旋转角度

Not too many years ago, artists on a game project would prerotate all sprites in order to preserve quality. Back in the early days of game development, graphics hardware was very limited—which is why game programming in the “early years” was such a black art, because it required extensive knowledge of the hardware in order to eke out every possible CPU cycle to the fullest. Most games for Nintendo’s original NES fit on a 512kB ROM cartridge. Compare that with games today, in which a single sprite animation stored as a texture might take up a few megabytes.

多年前，游戏项目中的美术人员会预先旋转所有精灵以保持质量。在游戏开发早期，图形硬件非常有限——这就是为什么“早期”的游戏编程是一门黑箱技艺，因为它需要广泛的硬件知识，以充分榨取每一个可能的 CPU 周期。任天堂最初 NES 的大多数游戏都适合存放在 512kB ROM 卡带中。将其与当今的游戏相比，如今单个作为纹理存储的精灵动画可能会占用几兆字节。

Figure 8.1 shows an example of the rotation frames often used in early games. The first direction is usually 0 degrees (north), and each successive frame is 45 degrees clockwise, as listed in Table 8.1.

图 8.1 显示了早期游戏中常用的旋转帧示例。第一个方向通常是 0 度（北），每个后续帧顺时针旋转 45 度，如表 8.1 所示。

FIGURE 8.1 A sprite pointing in the most common eight directions.

图 8.1 指向最常见八个方向的精灵。

![](img/d41fcfb94f02022f7416ccf67661ae3f_116_0.png)

### TABLE 8.1 Sprite Rotation Frame Directions and Angles

### 表 8.1 精灵旋转帧方向和角度

| Direction | Angle/Degrees |
| --- | --- |
| North | 0 |
| Northeast | 45 |
| East | 90 |
| Southeast | 135 |
| South | 180 |
| Southwest | 225 |
| West | 270 |
| Northwest | 315 |

| 方向 | 角度/度数 |
| --- | --- |
| 北 | 0 |
| 东北 | 45 |
| 东 | 90 |
| 东南 | 135 |
| 南 | 180 |
| 西南 | 225 |
| 西 | 270 |
| 西北 | 315 |

As the number of frames increases, so does the quality of the rotated animation, at which point we might end up with the 32 frames of rotation shown in Figure 8.2. Despite the large number of animation frames here in the form of a sprite sheet, this is not truly animation; it is just a prerendered rotation sequence. Each angle in the 32 frames of rotation represents 11 degrees of rotation. In this situation, compared to the 8-frame rotation, with 45 degrees per angle, you can see that there are four times as many frames for much higher quality.

随着帧数的增加，旋转动画的质量也随之提高，此时我们可能会得到图 8.2 所示的 32 帧旋转。尽管这里以精灵表的形式包含大量动画帧，但这并非真正的动画；它只是一个预渲染的旋转序列。32 帧旋转中的每个角度代表 11 度的旋转。在这种情况下，与 8 帧旋转（每个角度 45 度）相比，你可以看到帧数是原来的四倍，质量要高得多。

![](img/d41fcfb94f02022f7416ccf67661ae3f_117_0.png)

### FIGURE 8.2 A 32-frame pre-rotated sprite sheet.

### 图 8.2 32 帧预旋转精灵表。

Rotation actually takes place around the origin, and in trigonometric terms, we're still working with the Cartesian coordinate system. Figure 8.3 shows an illustration of a point being rotated around the origin a certain interval.

旋转实际上是围绕原点进行的，在三角学术语中，我们仍然使用笛卡尔坐标系。图 8.3 展示了一个点围绕原点旋转一定间隔的示意图。

FIGURE 8.3 Rotation takes place around the origin (0,0) in Cartesian coordinates.

图 8.3 旋转在笛卡尔坐标系中围绕原点 (0,0) 进行。

![](img/d41fcfb94f02022f7416ccf67661ae3f_118_0.png)

### Sprite Class Changes

### 精灵类更改

We have been slowly adding new features to the Sprite class over the past two hours, and now the class will receive some much-needed rotation know-how. First, to differentiate between the old velocity and what we will need for rotational velocity, I have renamed the old velocity variable to velocityLinear, which is still a Vector2. A new variable has been added to the Sprite class called velocityAngular. A support method has been added, called Rotate(). Assuming that the velocityAngular property variable is set to a value other than zero, the Rotate() method will cause the sprite to rotate automatically (as the Move() method did for linear velocity in the preceding hour). Here is our new Sprite class:

在过去两个小时里，我们一直在逐渐为 Sprite 类添加新功能，现在该类将获得一些急需的旋转知识。首先，为了区分旧速度和我们需要的旋转速度，我将旧速度变量重命名为 velocityLinear，它仍然是 Vector2。向 Sprite 类添加了一个名为 velocityAngular 的新变量。添加了一个名为 Rotate() 的支持方法。假设 velocityAngular 属性变量设置为非零值，Rotate() 方法将导致精灵自动旋转（就像上一小时中 Move() 方法对线性速度所做的那样）。以下是我们的新 Sprite 类：

### LISTING 8.1 Source code for the even further improved Sprite class!

### 清单 8.1 进一步改进的 Sprite 类源代码！

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D p_image;
    public Vector2 position;
    public Vector2 velocityLinear;
    public Color color;
    public float rotation;
    public float velocityAngular;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        p_image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        velocityAngular = 0.0f;
    }

    public bool Load(string assetName)
    {
        try
        {
            p_image = p_content.Load<Texture2D>(assetName);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        p_spriteBatch.Draw(p_image, position, color);
    }

    public void Move()
    {
        position += velocityLinear;
    }

    public void Rotate()
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation = 0.0f;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2;
    }
}
```

### Drawing with Rotation

### 带旋转的绘制

Besides the rotation code, some huge changes have had to be made to the Draw() method to accommodate rotation. We're using the seventh and final overload of the SpriteBatch.Draw() method, which looks like this:

除了旋转代码之外，为了适应旋转，Draw() 方法还必须进行一些重大更改。我们使用的是 SpriteBatch.Draw() 方法的第七个也是最后一个重载，如下所示：

```
public void Draw( Texture2D texture,
    Vector2 position,
    Rectangle? sourceRectangle,
    Color color,
    float rotation,
    Vector2 origin,
    float scale,
    SpriteEffects effects,
    float layerDepth );
```

There are nine parameters in this version of Draw(), which is capable of servicing all of our sprite needs for the next few chapters. But first things first: the rotation factor. The fifth parameter requires the rotation value as a float, so this is where we will pass the new rotation property (added to the preceding class).

此版本的 Draw() 中有九个参数，足以满足未来几章中所有精灵的需求。但首先要解决首要问题：旋转因子。第五个参数要求以 float 类型传递旋转值，因此我们将在此处传递新的 rotation 属性（添加到前面的类中）。

For rotation to work correctly, we need to pass the right value for the origin parameter. The origin defines the point at which rotation will occur. If we pass Vector2.Zero, as in the sample call

为了使旋转正确工作，我们需要为 origin 参数传递正确的值。原点定义了旋转发生的点。如果我们传递 Vector2.Zero，如示例调用中所示

```
Vector2 origin = new Vector2(0, 0);
float scale = 1.0f;
p_spriteBatch.Draw(image, position, null, color, rotation, origin,
scale, SpriteEffects.None, 0.0f);
```

then the origin is set to the upper-left corner of the sprite (0,0), causing the result to look as shown in Figure 8.4, with the image rotation around the upper left.

则原点将设置为精灵的左上角 (0,0)，导致结果如图 8.4 所示，图像围绕左上角旋转。

**FIGURE 8.4** The origin parameter defines the point at which rotation takes place.

**图 8.4** origin 参数定义了旋转发生的点。

![](img/d41fcfb94f02022f7416ccf67661ae3f_120_0.png)

We need to calculate the center of the image so that it will rotate correctly from the center of the image rather than the upper-left corner. This can be calculated easily enough using the width and height of the image:

我们需要计算图像的中心，以便它能从图像中心而不是左上角正确旋转。这可以使用图像的宽度和高度轻松计算：

```
Vector2 origin = new Vector2(Image.Width / 2, Image.Height / 2);
float scale = 1.0f;
p_spriteBatch.Draw(image, position, null, color, rotation,
origin, scale, SpriteEffects.None, 0.0f);
```

This is the new and final code for Draw() at this point. We will also make minor changes to it again in the next section on scaling. The new version is shown in Figure 8.5.

这是 Draw() 目前的新代码和最终代码。我们将在下一节关于缩放的内容中再次对其进行小幅更改。新版本如图 8.5 所示。

**Did you know?** Changing the origin to the center of the sprite’s image affects its position as well as rotation center—the origin becomes the focus for the position, even if the sprite is not rotated (with rotation set to 0.0f).

**你知道吗？** 将原点更改为精灵图像的中心会影响其位置以及旋转中心——原点成为位置的焦点，即使精灵未旋转（旋转设置为 0.0f）。

