

## 第 18 小时

## 播放音频

本小时你将学到：

- Windows Phone 音频
- 简单音频播放
- 添加音频内容
- 播放音频片段
- 音频片段长度

本小时介绍在 WP7 上加载和播放音频文件。所有代码对于已经有 XNA 经验的人来说都会很熟悉，因为相同的 SoundEffect 代码可用于 Windows Phone 游戏中的音频播放。XNA 音频系统位于 Microsoft.Xna.Framework.Audio 命名空间。对于音频播放，我们使用 SoundEffect 和 SoundEffectInstance。WP7 不支持跨平台音频创建工具（XACT）或 XACT 项目，因此在 WP7 上只有音频文件的简单加载和播放。

## 开始使用 Windows Phone 音频

XNA 中的音频系统可以以两种不同的方式再现音效和音乐，但 WP7 平台仅支持其中一种。首先，我们可以直接从运行时加载的音频文件播放音频片段，支持最常见的音频文件格式。其次，在 XNA 中，我们可以使用 Microsoft 的跨平台音频创建工具，也称为 XACT，它更常用于具有许多音频文件的复杂游戏。第一种方法涉及在我们自己的代码中加载和管理音频对象。第二种方法将大部分细节留给用于处理在编译时构建并随后从对象容器中提供的 XACT 资源的类。但我们不能在 WP7 项目中使用 XACT，因此我们将改为了解第一种也是唯一的选项。我们将以音频系统的示例介绍 Microsoft.Xna.Framework.Audio 命名空间中的音频系统。

## 简单音频播放

在 XNA 项目中让音频播放有一种非常简单的方法：使用 SoundEffect 类。使用 SoundEffect 资源有一个确实无法避免的缺点：内容项目容易被资源文件弄得杂乱无章。即便如此，SoundEffect 类仍然方便且易于使用。一个名为 SoundEffectInstance 的辅助类也与 SoundEffect 配合用于音频播放。SoundEffect 本身有一个 Play() 方法，但它很基础。SoundEffectInstance.Play() 更强大且更通用。

## 添加音频内容

### 亲自动手

在播放音频片段之前，我们必须将其添加到内容系统中。

1. 首先，在解决方案资源管理器中右键单击 Content 项目，选择 Add，然后选择 Existing Item，如图 18.1 所示。这将打开添加现有文件对话框。

图 18.1 将现有音频文件添加到内容项目。

![](img/d41fcfb94f02022f7416ccf67661ae3f_270_0.png)

2. 找到要添加到项目的音频文件。在文件浏览器中选择该文件，然后单击 OK 按钮。

### 加载音频资源文件

以下音频文件类型可以添加到 XNA 项目中以与 SoundEffect 类一起使用，但请记住 WP7 不支持 XACT：

- XAP
- WAV
- WMA
- MP3

你可以按照如下方式在类顶部的全局部分中声明变量来创建 SoundEffect 类的实例：

```
SoundEffect clip;
```

SoundEffect 对象在通常的 LoadContent() 函数中创建，与所有其他资源文件一起加载：

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    font = Content.Load<SpriteFont>("Arial");
    clip = Content.Load<SoundEffect>("sound_clip");
}
```

### 播放音频片段

可以使用 SoundEffect.Play() 方法播放音频片段。Play() 有简单版本和重载版本，后者让你可以控制 Volume、Pitch 和 Pan 属性。音频片段直接从对象播放，如下所示：

```
clip.Play();
```

### 音频片段长度

SoundEffect 类中真正有用的属性只有一个：Duration。此属性以秒为单位给出音频片段的长度。在示例程序（简单音频演示）的 Draw() 函数中，你可以打印出音频片段的长度。

```
string text = "Clip length: " + clip.Duration.ToString();
spriteBatch.DrawString(font, text, Vector2.Zero, Color.White);
```

说到在游戏代码中播放音频片段，这个类几乎没什么帮助。我们需要一个功能更多的类。

## SoundEffectInstance

SoundEffect 类可以工作，但单独使用效果不佳。一方面，播放的 SoundEffect 片段在复杂的音频环境中（同时播放音乐和不同的音效）效果不佳。为此，我们需要一个支持混音的重复播放辅助类。该类称为 SoundEffectInstance。这才是我们播放音频片段时真正想要使用的类。

SoundEffectInstance 类通过额外的属性和方法增强了 SoundEffect 的基本功能，使其在现实世界的游戏中更有用。在 LoadContent() 中加载 SoundEffect 后，我们可以从其 CreateInstance() 方法创建 SoundEffectInstance 类的实例：

```
SoundEffect clip = Content.Load<SoundEffect>("sound_clip");
SoundEffectInstance clipInst = clip.CreateInstance();
```

此类提供了几个有用的方法：Play()、Stop()、Pause() 和 Resume()。并且 Volume、Pitch 和 Pan 属性已从参数移至真正的类属性，我们可以在 Play() 方法之外修改它们。此外，我们可以使用 IsLooping 属性在播放期间使音频片段循环。

## MySoundEffect 类

我准备了一个辅助类，其唯一目的就是将 SoundEffect 和 SoundEffectInstance 对象与一个 Load() 方法结合起来。我们将在接下来的示例中使用这个辅助类。该类的源代码在清单 18.1 中。

### 清单 18.1 MySoundEffect 类的源代码

```
public class MySoundEffect
{
 private ContentManager p_content;
 private SoundEffect effect;
 public SoundEffectInstance instance;

 public MySoundEffect(ContentManager content)
 {
 p_content = content;
 effect = null;
 instance = null;
 }

 public void Load(string assetName)
 {
     effect = p_content.Load<SoundEffect>(assetName);
     instance = effect.CreateInstance();
 }
}
```

## 创建音频演示程序

音频演示程序是 WP7 音频的完整示例，还带有一些用户输入功能，如图 18.2 所示。屏幕上有五个按钮，可以触摸来播放加载到程序中的五个音频片段。

![](img/d41fcfb94f02022f7416ccf67661ae3f_273_0.png)

图 18.2 音频演示程序。

## Button 类

音频示例项目使用一个名为 Button 的辅助类在屏幕上绘制带编号的按钮，这些按钮响应屏幕触摸输入事件。Button 类需要一个名为 button.png 的位图文件，它只是一个边缘带有边框的透明图像。清单 18.2 包含 Button 类的源代码。

### 清单 18.2 Button 类

```
public class Button : Sprite
{
    public string text;
    private SpriteBatch p_spriteBatch;
    private SpriteFont p_font;

    public Button(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font) : base(content, spriteBatch)
    {
        p_spriteBatch = spriteBatch;
        p_font = font;
        Load("button");
        text = "";
        color = Color.LightGreen;
    }

    public void Draw()
    {
    base.Draw();
    Vector2 size = p_font.MeasureString(text);
    Vector2 pos = position;
    pos.X -= size.X / 2;
    pos.Y -= size.Y / 2;
    p_SpriteBatch.DrawString(p_font, text, pos, color);
    }

    public bool Tapped(Vector2 pos)
    {
    Rectangle rect = new Rectangle((int)pos.X, (int)pos.Y, 1, 1);
    return Boundary().Intersects(rect);
    }
}
```

## 音频演示源代码

音频演示项目的主要源代码在清单 18.3 中。所需资源是一个按钮图像和五个名为 clip1、clip2、clip3、clip4 和 clip5 的音频文件。

### 清单 18.3 音频演示程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
GraphicsDeviceManager graphics;
SpriteBatch spriteBatch;
TouchLocation oldTouch;
SpriteFont font;

Button[] buttons;

MySoundEffect[] sounds;
int current = -1;

public Game1()
{
graphics = new GraphicsDeviceManager(this);
Content.RootDirectory = "Content";
TargetElapsedTime = TimeSpan.FromTicks(333333);
oldTouch = new TouchLocation();
}
}
```

