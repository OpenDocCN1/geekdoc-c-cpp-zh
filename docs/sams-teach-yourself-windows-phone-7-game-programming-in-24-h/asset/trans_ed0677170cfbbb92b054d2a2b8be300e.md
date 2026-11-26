

## 问答

**Q.** 如果精灵没有出现在它应该出现的位置，即使将其硬编码到特定的 X,Y 位置，问题最可能的原因是什么？

**A.** 首先，检查图像是否为 null，然后验证原点是否已设置。

**Q.** 当我的精灵在动画时，它似乎会向上（或向左）折叠，看起来有点像翻书动画而不是动画。哪里出了问题？

**A.** 这是一个非常常见的问题。解决方案是检查精灵表图像中帧的宽度和高度，因为你的代码可能相差一个像素。

## 工作坊

## 小测

- 1. 我们给包含行和列动画帧的图像起了什么名字？

- 2. 计算源动画帧时涉及的两个最重要的属性是什么？

- 3. 绘制带旋转的精灵时，角度应该是弧度还是角度？

## 答案

- 1. 一个“精灵表”

- 2. 列和当前帧

- 3. 弧度

## 练习

本小时的动画示例支持基础用户输入，以便飞船可以上下移动来躲避小行星。这本身几乎就是一个完整的游戏。看看你能用这个初始游戏玩法做什么，并把它做成一个完整的游戏！如果飞船被击中时会爆炸，而不是仅仅增加“击中”计数，那会很酷。小行星在击中飞船时也只是环绕过去。相反，小行星从另一侧重新出现时应该被随机化，以便在玩家看来，它们是更大小行星场中的完全新的障碍物。如果你觉得非常有创意，我们可以借用千年隼并添加一些 TIE 战斗机和 TIE 轰炸机，但这需要从卢卡斯影业获得昂贵的许可。官方来说，是这样。

本页故意留空

## 第 15 小时

## 帧动画变换

### 本小时你将学到：

- 带颜色修改的帧绘制
- 原点优化
- 再探 CycleColorBounce
- 带变换修改的帧绘制
- 自定义帧动画
- 动画更新
- 动画修改演示

现在我们将暂停所有紧张的基础代码构建，使用 Sprite 类并做出必要的修改，可以说，将其投入生产。该类现在支持颜色动画、变换动画（即随时间变化的移动、旋转和缩放）以及帧动画。但我们尚未测试三者的组合。当我们对仅一帧动画执行变换时，会出现什么问题吗？我们将在本小时中探讨这一点及更多内容。为了区分两种“动画”，我将使用“修改”或“mods”一词来指代应用于精灵的颜色和变换更改，并从现在起保留“动画”一词仅用于帧动画。“变换”也指对精灵所做的定义其在游戏中行为的基本更改，这在本小时中也有涉及。

## 带颜色修改的帧绘制

我们将首先使用颜色修改（在“第 12 小时：精灵颜色动画”中开发）测试帧动画系统，然后深入变换修改，并创建一个新的帧动画修改系统。

## 原点优化

精灵用于旋转的枢轴点，称为原点，是潜在的严重困难和挠头的来源。当重复发生的事件或计算可以自动化时，就应该自动化。只要精灵帧大小发生更改，原点也应随之修改。这需要一个方法或属性。目前，size 和 origin 在 Sprite 中都定义为公共 Vector2 变量：

```
public Vector2 size;
public Vector2 origin;
```

我们想做一个更改，以免破坏依赖 Sprite 类的任何先前代码，尽管如果有必要，那些先前的示例可以只使用该类的早期版本。也许做到这一点的最简单方法是使用属性，将 size 设为私有。这将需要对 Sprite 类进行多处更改，因为 size 被频繁使用。

## 亲自试一试

## Sprite 类修改以支持，嗯，修改

我们将对前一章的 Sprite 类进行更改，以支持带帧动画支持的精灵的颜色和变换动画。

- 1. 首先，我们将对 Sprite 进行变量更改：
  //public Vector2 size;
  private Vector2 p_size;

- 2. 接下来，我们将处理构造函数中的初始化：
  //size.X = size.Y = 0;
  size = Vector2.Zero;

- 3. 现在我们将处理新属性，对枢轴/原点的更改将自动完成：
  public Vector2 size
  {
      get { return p_size; }
      set
      {
          p_size = value;
          origin = new Vector2(p_size.X / 2, p_size.Y / 2);
      }
  }

- 4. 类中使用 size 的其他位置之一是在 Load() 中，必须按如下修改。请注意，由于现在使用了属性，新的代码行也会导致 origin 发生更改。我们现在已经开始在 Sprite 类内部看到这个属性的好处，在外部同样有帮助。现在，我们仍然可以在需要时手动更改 origin（例如，回想一下第 13 小时的时钟，它需要手动设置时钟指针的 origin 才能正确旋转）。只需记住，更改 size 会自动更改枢轴点 (origin)。

```
public bool Load(string assetName)
{
    try
    {
        image = p_content.Load<Texture2D>(assetName);
        origin = new Vector2(image.Width / 2, image.Height / 2);
    }
    catch (Exception) { return false; }

    //size.X = image.Width;
    //size.Y = image.Height;
    size = new Vector2(image.Width, image.Height);

    return true;
}
```

## 再探 CycleColorBounce

CycleColor 类是在第 12 小时引入的，作为一种将任何颜色朝所需方向淡化的方法，可以变为纯红、全白、淡入黑色，或中间的任何组合。随后开发了一个名为 CycleColorBounce 的子类，它可以执行相同的颜色变换，但在达到限制时不会自动停止动画。相反，它将继续循环。我们还考虑过一个名为 SolidColorDual 的类，它不进行实际的颜色更改，但在某些情况下很有帮助，只需要纯色而无需手动更改基础 Sprite.color 属性。换句话说，无需在类中创建额外的“旧颜色”样式属性，SolidColor 就允许精灵暂时更改颜色然后返回。

尽管原则上颜色修改相对简单，但讽刺的是，我们的颜色修改类反而是最复杂的。这里再次在清单 15.1 中列出了 Animation 子类以供参考，因为我们在示例中使用它们。有关完整说明，请参阅第 12 小时。只需记住，传递给构造函数的颜色参数是变化值，而不是颜色分量。

## 清单 15.1 CycleColor 类回顾（仅供参考，非新代码）

```
public class CycleColor : Animation
{
    public int red, green, blue, alpha;

    public CycleColor(int red, int green, int blue, int alpha)
    : base()
    {
        this.red = red;
        this.green = green;
        this.blue = blue;
        this.alpha = alpha;
        animating = true;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;

            if (R < 0 || R > 255 || G < 0 || G > 255 ||
                B < 0 || B > 255 || A < 0 || A > 255)
            {
                animating = false;
            }

            modified = new Color(R, G, B, A);
        }

        return modified;
    }
}
```

```
public class CycleColorBounce : CycleColor
{
    public int rmin, rmax, gmin, gmax, bmin, bmax, amin, amax;

    public CycleColorBounce(int red, int green, int blue, int alpha)
    : base(red, green, blue, alpha)
    {
        rmin = gmin = bmin = amin = 0;
        rmax = gmax = bmax = amax = 255;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;
```
