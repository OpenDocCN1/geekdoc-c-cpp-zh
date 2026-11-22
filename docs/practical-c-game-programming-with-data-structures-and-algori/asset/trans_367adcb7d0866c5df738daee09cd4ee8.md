

![](img/175d555d71dc6eb73bedfa229b3f8dfe_37_0.png)

图 1.2 – 从 Microsoft 下载 VS2022

安装 VS2022 时，请确保启用“使用 C++ 的桌面开发”模块，以便与 IDE 一起安装 C++ 编译器。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_37_1.png)

图 1.3 – 安装带有 C++ 编译器的 VS2022 IDE

接下来，让我们从 GitHub 下载 Knight。

## 从 GitHub 下载 Knight 解决方案

你可以将 Knight 解决方案从 GitHub 仓库（https://github.com/PacktPublishing/Practical-C-game-Programming-with-Data-Structures-and-Algorithms）克隆到本地计算机上的一个文件夹中，例如 C:\Knight。

克隆的根文件夹包含以下子文件夹和文件：

- /.git: 包含 Git 版本控制信息
- /Knight: 包含 Knight 和演示项目
- /raylib: 包含 raylib 库
- /resources: 包含将用于演示的 3D 模型、图像、音频资源等
- .gitignore: 指定版本控制系统应忽略哪些文件和目录
- License: 包含许可证信息
- README.md: 包含关于仓库的 README 信息

在 Visual Studio 中，打开 <Install Folder>/Knight/Knight.sln，生成解决方案，然后按播放按钮运行 Demo1。它应该打开游戏窗口并显示游戏场景。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_38_0.png)

图 1.4 – Demo1 截图

使用鼠标左键和右键在角色的 Walk 和 Run 动画之间切换。

接下来，我们将深入探讨本演示中使用的图形库和 SDK，以及其源代码。让我们先解释一下本演示中使用的图形库 raylib。

## 使用 raylib 图形库

raylib 是一个用 C 编写的简单、免费开源的编程库，主要用于视频游戏开发。它支持创建 2D 和 3D 游戏以及图形应用程序，提供广泛的函数和实用工具，用于图形处理、输入管理、音频集成和物理模拟。

raylib 轻量且跨平台，兼容 Windows、macOS、Linux 及其他操作系统。其简单性使其适合各级开发者使用，并有清晰的 API 文档和实用示例支持。虽然缺乏花哨的界面、可视化辅助工具和 GUI 工具，但 raylib 通过强大的代码示例和全面的功能弥补了这一不足。

本书提供的游戏引擎 Knight 和示例均基于 raylib 开发。当你从此书的 GitHub 仓库检出示例项目时，raylib 已集成到下载的包中并配置完善。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_39_0.png)

## 附加资源

如果你想进一步探索 raylib，可以从其仓库下载：https://github.com/raysan5/raylib。官方 raylib 示例也可访问：https://www.raylib.com/examples.html。

以下截图显示了 raylib 的主页：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_40_0.png)

图 1.5 - 访问 raylib.com 主页

在了解 raylib 及其图形渲染功能后，我们现在准备好探索专为本书示例开发的自定义图形 SDK Knight 了。

## 介绍 Knight

Knight 是一个基于 raylib 构建的用 C++ 编写的面向对象编程（OOP）封装库。作为更高级的引擎层，Knight 提供了增强的游戏开发工具，旨在通过抽象掉 raylib 特定的渲染细节来简化你的流程。让我们来查看 Knight 包含的新功能。

## Knight 中的新增功能

除了 raylib 的基本渲染和低级操作外，Knight 还引入了更高级的概念和工具。这些包括围绕 Start、Update、DrawFrame 和 EndGame 函数构建的精简游戏流程结构。Knight 还定义了 Scene、SceneObject 和 ObjectComponent 等关键概念，以便创建分层场景。

接下来，让我们开始了解游戏流程结构。

## 介绍游戏流程结构

Knight 采用非常简单的结构设计，仅包含最基本的游戏流程元素。使用 Knight 很简单：你只需继承 Knight 类并重写其四个成员函数：Start、Update、DrawFrame 和 EndGame。下面的流程图说明了这四种策略在游戏流程中是如何相互关联的：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_41_0.png)

图 1.6 - Knight 游戏流程结构

流程图中的节点代表成员函数：

- Start 函数用于初始化游戏，包括生成场景对象、设置场景相机、配置光照效果等。
- Update 函数负责处理游戏逻辑，例如处理玩家输入、非玩家角色（NPC）行为、碰撞检测、交互、网络通信等。
- DrawFrame 函数根据当前场景状态绘制所有 2D 图像和 3D 网格，以可视化游戏帧。
- EndGame 函数负责在游戏关闭前销毁场景对象、释放资源、释放内存并恢复游戏状态。

以下代码片段演示了 Demo1 类如何扩展 Knight 类并重写四个成员函数：

```
#pragma once
#include "Knight.h"
class Demo1 : public Knight
{
public:
    void Start() override;
    void EndGame() override;
protected:
    void Update(float ElapsedSeconds) override;
    void DrawFrame() override;
};
```

基于新类成员函数的声明，你可以编写代码来实现这些函数。实现的主要任务是构建游戏场景。游戏场景由按层级树结构排列的场景对象组成。

## 介绍 Scene、SceneObject 和组件

Knight 引入了场景的概念，表示一个包含各种场景对象的游戏世界。这些对象按层级树结构组织，每个对象可以有多个子对象，子对象会随其父对象一起移动、缩放和旋转。这种结构允许高效地管理和转换游戏世界中的对象。

在游戏场景中，所有对象都必须添加到层级结构中，从一个包含所有其他场景对象的单个根对象开始。此根对象充当基础，确保游戏场景具有清晰且有条理的结构。

场景角色扩展了场景对象，并包含处理其缩放、位置和旋转的转换信息。子角色根据其父对象计算相对转换，提供一致的世界转换数据。

场景对象还可以通过多个组件进行增强，例如相机、模型、基本图形、精灵、效果等。这些组件为场景对象添加功能和视觉元素，从而能够创建复杂且动态的游戏场景。

通过使用这种层级结构和组件系统，Knight 为游戏开发提供了一个灵活且强大的框架。请参阅图 1.7 以查看 Demo1 项目的场景结构：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_43_0.png)

图 1.7 - Demo1 场景结构

构建场景后，游戏将如截图所示（见图 1.4）。当城堡旋转时，连同它一起，子对象——Cube、Cylinder、Sphere 和 Cone——将围绕城堡旋转。

现在你已经了解了 Demo1 的外观，让我们揭开细节，深入探讨 Demo1 的源代码。

## 探究 Demo1.cpp

Demo1 是一个演示如何使用 Knight 引擎创建游戏场景并添加场景对象的项目。在本项目中，创建并添加了八个场景对象到场景中：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_44_0.png)

图 1.8 - Demo1 场景和场景对象

- 主相机是一个位于坐标 (60, 60, 60) 的透视相机，并指向目标坐标 (0, 10, 0)。图 1.8 是从相机视角拍摄的截图，因此相机本身在图像中不可见。

## 注意

坐标表示 3D 空间中的位置，每个分量（X、Y、Z）代表一个空间轴。详细说明如下：

- X 坐标 (60)：沿水平轴（左右）的距离
- Y 坐标 (60)：沿垂直轴（上下）的距离
- Z 坐标 (60)：沿深度轴（前后）的距离

坐标单位取决于场景的比例，例如米、厘米或像素。

