

## Workshop

### Quiz

- 1. 我们如何判断两个对象是否彼此靠近？
- 2. 我们使用什么 XNA 函数来将一个对象移向另一个对象？
- 3. 我们如何判断两个对象是否接触？

### Answers

- 1. 通过使用 Distance() 函数
- 2. Math.Atan2()
- 3. 通过使用碰撞检测

### Exercises

当机器人清洁器彼此碰撞时，模拟会产生一些有趣的结果。仔细研读代码会发现一个 while 循环，当机器人与另一个机器人碰撞时，它会导致一个机器人跳开，以便快速解决碰撞问题。尝试删除这段代码，使机器人可以彼此碰撞而不会出现意外，并运行模拟以查看会发生什么。最终，大多数或所有机器人精灵会发生什么？

本页故意留空

## HOUR 12

## Sprite Color Animation

本小时你将学到：

- 基础动画
- 主动画类
- 颜色动画
- 纯色动画
- 颜色循环
- 颜色反弹

颜色动画是一个不常被讨论的主题，可能是因为在游戏设计中，其可能性往往没有得到足够重视，或者设计者没有意识到这种技术的价值。为颜色制作动画是指在游戏对象中循环颜色，以产生有趣的特效。最简单的例子是一个逐渐消失的游戏对象，这或许是 _唯一_ 多年来真正得到广泛使用的颜色动画，用于表示一个正在消失、被杀死或被移除的对象，具体取决于游戏的主题。SpriteBatch 的功能包括使用任何 RGBA 颜色绘制纹理的能力，颜色的任何分量（红、绿、蓝、Alpha）都可以随时更改。诀窍是学习如何根据时间以所需速率转换颜色，然后为动画定义属性，使其来回切换、循环（以创建“闪烁”效果）、遵循正弦波模式，等等。我们将通过示例代码研究这些可能性，并编写一个基础 Animation 类，它将在下一小时与 Sprite 和变换动画一起使用。这将使你对面向对象编程的一个非常好的示例有扎实的了解。

## Getting Started with Color Animation

我们将从一个新的 Animation 类开始，它可以转换精灵的颜色，作为第一种“可视”形式的动画。在下一小时，将向这个新类添加基本变换，以便平移、旋转、缩放和速度可以作为动画参数使用。然后，Animation 类将在第 14 小时“精灵帧动画”中进一步扩展，以包括基于自定义艺术作品的帧动画。

构建一个与 Sprite 类协同工作但又不渗入 Sprite 类（即不破坏它）的动画系统时，首先要考虑的重要一点是：设计动画系统，使其使用变换或变化值，而不是 Sprite 的内部属性。Animation 将是 Sprite 的一个被动、非侵入式助手，生成程序员可以根据需要使用或忽略的变换值。Animation 可以集成在 Sprite 内部，或者一个或多个动画可以在主程序代码中应用于精灵。

这个动画系统的第二个重要方面是，应用于精灵的动画不会是永久的。单个动画会被处理到结束，然后被移除。这使我们能够编写“发射即忘”式的动画代码：设置一个动画事件，将其打开，然后只是看着它运行。完成后，动画对象会被删除。现在，如果你希望动画继续，那也完全没问题。你可以控制何时何地将动画属性设置为 false（这将导致它被移除）。为了以这种“发射即忘”的方式工作，Sprite 类需要能够同时处理多个动画。这需要一个托管列表。

## The Main Animation Class

主动画类或基础 Animation 类，所有“功能性”动画子类都将从中派生，必须具备用于修改 Sprite 中属性的某些方法。如果我们想为颜色制作动画，必须包含 ModifyColor() 方法。如果我们想为缩放制作动画，则需要 ModifyScale() 方法。基础 Animation 类中实际上不需要很多这样的方法，因为我们只需要为会影响精灵外观或行为的事物制作动画。请记住，我们的 Sprite 类已经具备执行变换（更改位置、旋转和缩放）的能力。虽然可以为 Sprite 中的基本变换属性制作动画，但这种情况很少见。尽管如此，我们仍必须赋予程序员为变换制作动画的能力。清单 12.1 包含我们的基础 Animation 类。

## LISTING 12.1 Animation Class Source Code

```
public class Animation
{
    public bool animating;

    public Animation()
    {
        animating = false;
    }

    public virtual void Update()
    {
    }

    public virtual Color ModifyColor(Color original)
    {
        return original;
    }

    public virtual Vector2 ModifyPosition(Vector2 original)
    {
        return original;
    }

    public virtual float ModifyRotation(float original)
    {
        return original;
    }

    public virtual float ModifyScale(float original)
    {
        return original;
    }
}
```

## Using Animation as a Base Class

请注意 Animation 中的方法如何返回传递的参数。这是一种默认行为，只会延续子类未修改的任何属性。例如，如果我们只进行颜色动画，而不更改旋转或任何其他属性，那么旋转将被子类完全忽略，对正在处理的动画没有任何影响。我们将在本小时稍后查看一些变换动画的基本示例。

Animation 的子类应该至少重写一个 ModifyXXX() 方法才能做些有用的事情。除非至少修改了其中一个，否则不会发生动画，该类基本上什么也不做。另一方面，同一个类可以执行多种类型的动画！假设你希望一个精灵在屏幕上来回移动，同时旋转和缩放——这个动画系统可以处理该任务。然后，该精灵可用于碰撞测试，精灵行为的所有其他方面都保持不变！也许 Animation 最简单的功能性子类可能是这样的：

```
public class AnimationTemplate : Animation
{
    public AnimationTemplate()
        : base()
    {
    }

    public void Update()
    {
    }
}
```

你可以将其用作自定义动画的模板，只需重写任何 ModifyXXX() 方法（例如 ModifyColor()）来修改你想要影响精灵行为的属性即可。Update() 方法可用于通用处理。在接下来的两个小时里，我们将使用 Update() 作为帧动画和变换的通用“泵”或“电机”。请注意，你还可以向 Animation 子类添加任何所需的变量。你还可以重写修改方法的参数列表，以产生自定义结果（例如现有动画的自定义子集）。

## Modifications to the Sprite Class

Sprite 类需要进行一些更改以支持动画。首先，添加一个私有的 Animation 变量：

```
private Animation p_animation;
```

接下来，在 Sprite 构造函数中初始化该变量：

```
p_animation = null;
```

接下来，我们需要一个方法来设置当前动画。我们最终会用 List 替换它，并支持同时运行多个动画，但目前我们先从最基本的开始！

```
public void SetAnimation(Animation animation)
{
    p_animation = animation;
}
```

最后，我们需要一个新方法来启动动画！以下 Animate() 方法在接下来的两个章节中会发生很大变化。目前，我们只需要处理一种类型的动画（颜色循环）。

```
public void Animate()
{
    if (p_animation != null)
    {
        if (p_animation.animating)
        {
```

