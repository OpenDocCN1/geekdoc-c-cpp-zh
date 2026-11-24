
更多信息 本章大量使用 XNA 和 3D 功能。欢迎访问 http://msdn.microsoft.com/en-us/library/bb200104.aspx 了解这些主题的更多信息，这些主题超出了本书的范围。

## 创建 XNA 项目

为提供创建实时 3D 图像所需的支持，使用 XNA 项目作为光剑应用程序的基础是合理的。XNA 是一个 .NET 程序集，在 DirectX 之上形成了一个非常强大的封装层。

使用它，您可以创建适用于 Windows、Xbox 360 和 Windows Phone 操作系统的实时 3D 渲染应用程序。

更多信息 在 http://www.microsoft.com/en-us/download/details.aspx?id=23714 下载 XNA。

安装 XNA 后，您可以使用它创建一个简单的 Windows 游戏应用程序。图 11-2 显示了用于开始创建新应用程序的“添加新项目”功能。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_199_0.png)

图 11-2 为 Windows 创建 XNA 项目。

该应用程序包含两个项目——一个用于游戏本身，另一个用于内容（图片、声音等），如图 11-3 所示。

图 11-3 一个基本的 XNA 解决方案，包含一个游戏项目（KinectSabre）和一个内容项目（KinectSabreContent）。

目前，所有代码都位于 Game1.cs 类中，可以简化如下：

```
using System;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace KinectSabre
{
    public class Game1 : Microsoft.Xna.Framework.Game
    {
        readonly GraphicsDeviceManager graphics;

        public Game1()
        {
            graphics = new GraphicsDeviceManager(this)
            {
                PreferredBackBufferWidth = 800,
                PreferredBackBufferHeight = 600,
                GraphicsProfile = GraphicsProfile.HiDef,
            };

            IsFixedTimeStep = true;
            TargetElapsedTime = TimeSpan.FromMilliseconds(30);
            Content.RootDirectory = "Content";
        }

        protected override void Update(GameTime gameTime)
        {
            if (GraphicsDevice == null)
                return;

            base.Update(gameTime);
        }

        protected override void Draw(GameTime gameTime)
        {
            GraphicsDevice.Clear(Color.Black);

            // Base
            base.Draw(gameTime);
        }
    }
}
```

代码的主要部分位于 Game1 构造函数中，其中它初始化了一个刷新率为每秒 30 帧的 800 × 600 显示。稍后在处理着色器（用于特殊效果）时，HiDef 配置文件将很有用。您需要一块当前的显卡才能正确处理 HiDef 配置文件。如果您没有最新的显卡，可以使用 LoDef 配置文件，但在这种情况下，光剑周围的光晕将无法工作。

XNA 主要使用两种方法：Draw 和 Update。

- 当游戏确定是绘制帧的时间时，会调用 Draw。
- 当游戏确定需要处理游戏逻辑时，会调用 Update。

您负责在这两个方法中添加代码。目前，该应用程序仅显示黑屏，但它是一个非常快速的黑屏，因为 XNA 使用了显卡的全部性能！

## 连接到 Kinect 传感器

既然您已创建了应用程序的基础，现在需要连接到 Kinect 传感器。为此所需的代码与您在第 1 章“背景知识”中创建的基本代码完全相同。

```
KinectSensor kinectSensor;
void LaunchKinect()
{
    try
    {
        kinectSensor = KinectSensor.KinectSensors[0];

        kinectSensor.ColorStream.Enable(ColorImageFormat.RgbResolution640x480Fps30);
        kinectSensor.SkeletonStream.Enable(new TransformSmoothParameters()
        {
            Smoothing = 0.5f,
            Correction = 0.5f,
            Prediction = 0.5f,
            JitterRadius = 0.05f,
            MaxDeviationRadius = 0.04f
        });

        kinectSensor.Start();

        Window.Title = "KinectSaber - Sensor connected";
    }
    catch
    {
        kinectSensor = null;
        Exit();
    }
}
```

此代码与 Kinect 传感器建立链接并激活颜色和骨骼流。但它不添加事件处理程序来获取帧。您将使用拉取机制在需要时获取这些帧。

## 添加背景

创建光剑的下一步是向应用程序添加视频背景。为此，您需要 `SpriteBatch` 和 `Texture2D` 对象。`SpriteBatch` 是一个用于显示精灵的 XNA 对象，而 `Texture2D` 是一个用于存储图片的 XNA 对象。

将以下代码添加到您的 `Game1.cs` 类中：

```
SpriteBatch spriteBatch;
Texture2D colorTexture;
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    colorTexture = new Texture2D(GraphicsDevice, 640, 480, false, SurfaceFormat.Color);
}
```

XNA 在启动时会自动调用 `LoadContent` 方法。`colorTexture` 变量将用于显示 Kinect 视频。

然后，您必须更新 `Draw` 方法以使用 `spriteBatch` 绘制 `colorTexture` 变量：

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);

    GraphicsDevice.BlendState = BlendState.Opaque;
    spriteBatch.Begin();
    spriteBatch.Draw(colorTexture, new Rectangle(0, 0, GraphicsDevice.Viewport.Width,
    GraphicsDevice.Viewport.Height), Color.White);
    spriteBatch.End();
    // Base
    base.Draw(gameTime);
}
```

要将 Kinect 视频帧的内容复制到 `colorTexture` 变量中，您必须创建一个类似于此的 `GetVideoFrame` 方法：

```
byte[] bits;
void GetVideoFrame()
{
    if (kinectSensor == null)
    return;
    var frame = kinectSensor.ColorStream.OpenNextFrame(0);
    if (frame == null)
    return;
}
```

```
if (bits == null || bits.Length != frame.PixelDataLength)
{
    bits = new byte[frame.PixelDataLength];
}
frame.CopyPixelDataTo(bits);
UpdateColorTexture(bits);

// Reset textures used to null in order to update it
GraphicsDevice.Textures[0] = null;
GraphicsDevice.Textures[1] = null;
GraphicsDevice.Textures[2] = null;

// Update the texture
colorTexture.SetData(ColorBuffer);
}
```

```
private byte[] colorBuffer;
public void UpdateColorTexture(byte[] bits)
{
    if (colorBuffer == null)
        colorBuffer = new byte[640 * 480 * 4];

for (int index = 0; index < colorTexture.Width * colorTexture.Height; index++)
{
    byte b = bits[index * 4];
    byte g = bits[index * 4 + 1];
    byte r = bits[index * 4 + 2];

colorBuffer[index * 4] = b;
colorBuffer[index * 4 + 1] = g;
colorBuffer[index * 4 + 2] = r;
colorBuffer[index * 4 + 3] = 0;
}
}
```

因此，GetVideoFrame 方法查询当前的 Kinect 视频帧并检索所有相关位。使用此信息，它会调用 UpdateColorTexture 方法，该方法负责从原始 BGR 数据创建名为 colorBuffer 的 RGBA 缓冲区。最后，colorBuffer 缓冲区被传输到 colorTexture 变量。

接下来，您必须更改 Update 方法以调用 GetVideoFrame：

```
protected override void Update(GameTime gameTime)
{
    if (GraphicsDevice == null)
        return;
    GetVideoFrame();

base.Update(gameTime);
}
```

图 11-4 显示了使用该应用程序的结果。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_204_0.png)

图 11-4 使用 SpriteBatch 和 Texture2D 显示 Kinect 视频流。

## 添加光剑

创建增强现实应用程序的下一步是将光剑添加到从 Kinect 传感器获取的视频背景之上。

### 创建光剑形状

要添加光剑的形状，可以使用一个拉伸的 3D 盒子，这是一个简单的创建对象。首先，您必须创建一个名为 VertexPositionColor 的新类来存储立方体每个点的定义：

```
using System;
using System.Runtime.InteropServices;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace KinectSaber
{
    [StructLayout(LayoutKind.Sequential)]
    public struct VertexPositionColor : IVertexType
    {
        public Vector3 Position;
        public Vector4 Color;

        public static readonly VertexDeclaration VertexDeclaration;
```
