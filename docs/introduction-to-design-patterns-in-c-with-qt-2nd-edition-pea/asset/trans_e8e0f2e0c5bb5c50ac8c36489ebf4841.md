

![](img/12fdd2321a174fc4308428425c32fe0d_364_0.png)

图 10.3 菜单和工具栏中的可操作动作

## 10.1.2 练习：CardGame GUI

编写一个黑杰克游戏，包含以下操作：

- 新游戏
- 发新手牌
- 洗牌
- 要牌——索要另一张牌
- 停牌——评估我的手牌
- 退出——停止游戏

这些操作应通过菜单栏和工具栏提供，如图 10.4 所示的主窗口应用程序。游戏规则将在下文说明。

游戏开始时，用户和庄家各发一手牌。每手牌最初由两张牌组成。用户先出牌，决定通过“要牌”操作向自己的手牌中添加零张或多张牌。每次“要牌”会向其手牌中添加一张牌。用户通过“停牌”操作表示不再需要牌。

游戏的目标是获得不大于 21 的最高总点数。

为评估手牌，“面牌”（J、Q、K）计为 10 点，A 可以计为 1 点或 11 点，以较优者为准。其他每张牌都有一个数字，其点数等于该数字。如果手牌由 A 和 J 组成，则最好将 A 计为 11 点，使总分为 21。但如果手牌由 8 和 7 组成，并加入一张 A，则最好将 A 计为 1 点。

![](img/12fdd2321a174fc4308428425c32fe0d_365_0.png)

图 10.4 黑杰克截图

如果玩家的总点数大于 21，则该玩家“爆牌”（输掉），手牌结束。

如果玩家手牌中有五张牌且总点数不大于 21，则该玩家赢得该手牌。

用户赢、输或停牌后，庄家可以继续要牌，直到总点数大于 18。达到该状态后，庄家必须停牌，手牌结束。得分更接近但不大于 21 的玩家获胜。如果两者得分相等，庄家获胜。

手牌结束后，用户只能选择“发牌”、“新游戏”或“退出”。（“要牌”和“停牌”被禁用。）

用户选择“发牌”后，该选项应在手牌结束前保持禁用状态。

记录庄家和用户各自赢得的游戏数量，初始为零，每手牌的胜者总分加一。在牌上方显示这些总数。

在不重置牌组的情况下继续发牌，直到牌组用完或用户选择“洗牌”。

尽量复用或扩展你在 6.9.1 节中开发的 `CardDeck` 及相关类。通过为每张牌显示一张图片为游戏添加图形表示，可参考 9.5 节和 9.6 节。为每个 `QAction` 提供下拉菜单和工具栏。确保仅在游戏开始后才启用“要牌”和“停牌”。在窗口顶部的只读 `QSpinBox` 中显示牌组中剩余的牌数。新游戏应将赢得的游戏总数清零并重置牌组。

### 设计建议

尽量保持模型类与视图类分离，而非在模型类中添加 GUI 代码。保持模型与视图的强分离是良好的编程风格，并能使你的项目从头到尾更易于管理。图 10.5 展示了一种可能的解决方案设计。

![](img/12fdd2321a174fc4308428425c32fe0d_366_0.png)

图 10.5 黑杰克 UML 图

## 10.2 区域和 QDockWidgets

任何从 QMainWindow 派生的类都有停靠窗口区域，分别位于中心窗口的四个侧面，如图 10.6 所示。这些区域用于将次要窗口（也称为停靠窗口）附加到中心窗口。

![](img/12fdd2321a174fc4308428425c32fe0d_367_0.png)

图 10.6 QMainWindow 区域

可将 QDockWidget 视为另一个窗口部件的信封。它具有标题栏和内容区域，用于容纳其他窗口部件。根据其属性设置，QDockWidget 可以被取消停靠（从而“浮动”）、调整大小、关闭、拖动到不同位置，或由最终用户停靠到同一或不同的停靠窗口部件。多个停靠窗口部件占据同一停靠区域是可以的。

QMainWindow 在中心窗口部件和 QDockWidgets 之间正确创建可滑动的 QSplitter。用于管理停靠窗口区域的两个主要 QMainWindow 函数是

- 1. setCentralWidget(QWidget*)，用于建立中心窗口部件
- 2. addDockWidget(Qt::DockWidgetAreas, QDockWidget*)，用于将给定的 QDockWidget 添加到指定的停靠窗口区域

停靠窗口在集成开发环境中很重要，因为不同情况下需要不同的工具或视图。每个停靠窗口都是一个窗口部件，可以通过停靠机制轻松地“插入”主窗口，如图 10.7 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_368_0.png)

图 10.7 Designer 浮动 QDockWindows

像大多数 Qt 应用程序一样，用于设计和构建 GUI 的工具 Designer 大量使用停靠窗口。Designer 有一个窗口部件编辑器（中心窗口部件）以及用于以下工具的可停靠视图：

- 窗口部件框
- 对象检查器
- 属性编辑器
- 信号/槽编辑器
- 动作编辑器
- 资源编辑器

这些可停靠项不需要同时全部可见，因此有一个“视图”菜单，可根据需要选择或取消选择它们。QMainWindow::createPopupMenu() 返回此菜单，允许你从上下文菜单中使用它，或将其添加到工具栏或下拉菜单中。

## 10.3 QSettings：保存和恢复应用程序状态

大多数桌面应用程序都有供用户配置设置的方式。设置/首选项/选项需要持久化。QSettings 包含该机制。

QSettings 在首次使用前必须使用应用程序名称、组织名称和组织域进行初始化。这可防止一个应用程序的设置意外覆盖另一个应用程序的设置。但是，如果 QApplication 本身已设置此信息（如示例 10.7 所示），则 QSettings 默认构造函数将使用它。

```
EXAMPLE 10.7 src/widgets/mainwindow/mainwindow-main.cpp

#include "myapplication.h"
#include <QApplication>

int main(int argc, char ** argv) {
  QApplication app( argc, argv );
  app.setOrganizationName( "objectlearning" );
  app.setOrganizationDomain( "objectlearning.net" );
  app.setApplicationName( "mainwindow-test" );
  MyMainWindow mw;
  mw.show();
  return app.exec();
}
```

既然 QApplication 已初始化，你可以使用默认构造函数创建 QSettings 实例。

在开发新的 QMainWindow 应用程序时，你可能首先想要保存的持久化设置是窗口大小和位置。你可能还想保存应用程序打开的最近文档名称。

QSettings 管理持久化的键/值对映射。它是一个 QObject，并使用类似于 QObject 属性接口的 setValue() 和 value() 来设置和获取其值。它可用于存储在多次执行之间需要记住的任何数据。

QSettings 需要组织名称和应用程序名称，但使用默认构造函数时，QSettings 会从 QApplication 获取这些值。每个名称组合定义了一个唯一的持久化映射，不会与其他名称的 Qt 应用程序的设置冲突。

### 单状态模式

允许多个实例共享相同状态的类是单状态模式的一种实现。具有相同组织/应用程序名称的两个 QSettings 实例可用于访问相同的持久化文件数据。这使得应用程序可以从不同源文件轻松访问公共设置。

QSettings 是单状态模式的一种实现。

QSettings 数据持久化存储的实际机制取决于实现且非常灵活。其存储可能性包括 Win32 注册表（Windows 中）和你的 $HOME/.settings 目录（Linux 中）。有关更多详细信息，请参阅 QSettings API 文档。

QMainWindow::saveState() 返回一个 QByteArray，其中包含有关主窗口工具栏和停靠窗口部件的信息。此过程使用每个子窗口部件的 objectName 属性，因此确保每个名称唯一非常重要。

saveState() 有一个可选的 int versionNumber 参数。QSettings 对象使用键字符串 "state" 存储该 QByteArray。

QMainWindow::restoreState() 接受一个 QByteArray（presumably 由 saveState() 创建），并使用其中包含的信息将工具栏和停靠窗口部件恢复到先前的布局。它也有一个可选的 versionNumber 参数。在构造对象后读取设置，如示例 10.8 所示。

### 示例 10.8 src/widgets/mainwindow/myMainwindow.cpp

```
[ . . . ]

void MyMainWindow::readSettings() {
    QSettings settings;
    QPoint pos = settings.value("pos", QPoint(200, 200)).toPoint();
    QSize size = settings.value("size", QSize(400, 400)).toSize();
    QByteArray state = settings.value("state", QByteArray()).toByteArray();
    restoreState(state);
    resize(size);
    move(pos);
}
```

