

输入部件，采用“Plastique 风格”，如图 9.3 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_315_0.png)

图 9.3 输入部件

显示部件是非交互式的，例如 QLabel、QProgressBar 和 QPixmap。容器部件，例如 QMainWindow、QFrame、QToolBar、QTabWidget 和 QStackedWidget，包含其他部件。

前面描述的部件被用作构建块，以创建其他更复杂的部件，例如

- 用于向用户提问或弹出信息的对话框，例如 QFileDialog、QInputDialog 和 QErrorMessage
- 提供数据集合显示的视图，例如 QListView、QTreeView、QColumnView 和 QTableView，这四者全部如图 9.4 所示

此外，还有一些 Qt 类没有图形表示（因此它们不是部件），但用于 GUI 开发。它们包括

- Qt 数据类型—处理图形对象时使用 QPoint、QSize、QColor、QImage 和 QPixmap。
- 布局—这些是动态管理部件布局的对象。有特定的布局种类：QHBoxLayout、QVBoxLayout、QGridLayout、QFormLayout 等等。
- 模型—QAbstractItemModel 及其各种派生类（例如 QAbstractListModel 和 QAbstractTableModel），加上现成的具体派生类（例如 QSqlQueryModel 和 QFileSystemModel），都是 Qt 模型/视图框架的一部分，该框架具有内置机制，用于将模型与各种视图关联，以便对一个组件的更改会自动传递给其他组件。
- 控制器类—QApplication 和 QAction 都是管理 GUI 应用程序控制流的对象。QItemDelegate 在模型和视图之间充当控制器。

![](img/12fdd2321a174fc4308428425c32fe0d_316_0.png)

图 9.4 一个模型的四个视图

要查看以不同风格呈现的更多部件，请查看 The Qt Widget Gallery，2 其中包含以不同风格呈现部件的各种屏幕截图和源代码。

2 http://doc.trolltech.com/4.6/gallery.html

## 9.2 Designer 简介

Designer 是一个用于构建和编辑应用程序 GUI 的图形化程序。它具有拖放界面和一整套功能，可以节省大量编程时间和精力。Designer 会话的输出是一个名为 classname.ui 的 XML 文件，其中 classname 通常在 Designer 会话开始时指定。

在 QtCreator 中，Designer 已作为嵌入式“设计模式”包含在内，每当打开 .ui 文件时就会调用。Designer 还可以作为嵌入式应用程序在其他集成开发环境（IDE）中运行，前提是存在适当的 Qt Integration 包（例如 Eclipse、Microsoft Developer Studio、Xcode）。

classname.ui 文件可以描述带有子部件、布局和内部连接的 Designer 部件。XML 文件被翻译成 C++ 头文件，如第 9.7 节所述，但本节是关于使用 Designer 构建 GUI。

您可以将部件从部件框拖到中央部件（即部件编辑器）。在放置一些部件后，您可以在对象检查器中选择其中任何一个，并在属性编辑器中查看其属性，如图 9.5 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_317_0.png)

图 9.5 QtCreator 处于设计模式

在属性编辑器中，您可以更改任何属性，该更改会导致 classname.ui 文件中发生相应的更改。如果属性编辑更改了部件的外观，您可以立即在部件编辑器中看到更改。

当您将部件从部件框拖到部件编辑器时，Designer 会为它们赋予相当缺乏灵感且不具信息性的名称，但您可以轻松更改这些名称。

**注意**

大多数对象可以通过部件编辑器或对象检查器重命名，方法是单击左键选择部件然后按 F2，或者双击部件。如果您愿意，可以从属性编辑器设置 objectName。稍后，输入部件具有合理的名称将很重要，因为它们也将是由用户界面编译器 (uic) 生成的类的数据成员名称。

您可以通过切换到编辑信号/槽（F4）模式，在部件之间拖放连接，如图 9.6 所示。进入编辑信号/槽模式后，部件框将被禁用（您可以从带有信号的部件拖动连接到带有槽的部件（在部件编辑器中））。

![](img/12fdd2321a174fc4308428425c32fe0d_318_0.png)

图 9.6 Designer 编辑信号/槽模式

当您释放鼠标按钮时，会弹出配置连接对话框，如图 9.7 所示。它首先在左侧面板显示信号列表，选择其中一个后，兼容的槽会在右侧面板显示。选择一个槽并单击确定按钮后，连接详细信息会立即出现在信号/槽编辑器中。

![](img/12fdd2321a174fc4308428425c32fe0d_319_0.png)

图 9.7 配置连接

完成新连接的形成后，您可以按 F3 返回编辑部件模式。您始终可以使用可停靠的信号/槽编辑器查看或编辑现有连接（无论部件编辑器处于部件编辑模式、连接模式还是伙伴编辑模式，它都显示在图 9.6 底部附近）。您可以使用预览部件（Ctrl+Alt+R）预览刚刚形成的连接的动态行为，如图 9.8 所示。

即使此时尚未编写任何代码，您也可以立即使用 Designer 预览新创建的 .ui 文件的动态行为。第 9.7 节描述了如何将 .ui 文件与您自己的（数据处理）类集成。

![](img/12fdd2321a174fc4308428425c32fe0d_320_0.png)

图 9.8 部件预览

## 9.3 对话框

QDialog 是 Qt 对话框的基类。对话框窗口主要用于与用户进行简短交互。对话框窗口可以是模态或非模态。当程序调用静态 QMessageBox:: 或 QFileDialog:: 便捷函数时，模态对话框会弹出。当对话框显示在屏幕上时，同一应用程序中所有其他可见窗口的输入都被阻止。当用户关闭模态对话框后，可以恢复与应用程序的正常交互。QDialog::exec() 是将模态对话框显示在屏幕上的另一种方式。当用户完成所需响应时，对话框可以返回数据（例如字符串或数字）和/或对话框代码（QDialog::Accepted 或 QDialog::Rejected）。

您可以像任何 QWidget 一样 show() 一个 QDialog。在这种情况下，它是非模态的，用户仍然可以与应用程序的其他窗口进行交互。示例 9.1 展示了模态对话框与使用 show() 弹出的非模态对话框之间的区别。

### 示例 9.1 src/widgets/dialogs/modal/main.cpp

```cpp
#include <QtGui>
int main (int argc, char *argv[]) {
    QApplication app(argc, argv);
    QProgressDialog nonModal;
    nonModal.setWindowTitle("Non Modal Parent Dialog");
    nonModal.show(); 1
    nonModal.connect(&nonModal, SIGNAL(finished()),
    &app, SLOT(quit())); 2
    [ . . . ]
    QFileDialog fileDialog(&nonModal, "Modal File Child Dialog");
    // 2 modal dialogs; exec() takes over all user interactions until closed.
    fileDialog.exec();
    QMessageBox::question(0, QObject::tr("Modal parentless Dialog"),
        QObject::tr("Can you interact with other dialogs now?"),
        QMessageBox::Yes | QMessageBox::No);
    return app.exec();
}
[...]
```

- 1. 立即返回
- 2. 终止条件
- 3. 类似于进入事件循环；窗口关闭时返回。
- 4. 当 nonModal 关闭时退出

### 父部件和子部件

带有父部件的 QDialog 始终显示在其父部件前面。单击父部件也会提升对话框。对于非模态对话框，这有助于您避免不小心将它们隐藏在主窗口后面。模态对话框始终显示在由该应用程序创建的其他部件之上，无论是否有父子关系。

### 输入对话框

有许多预定义的输入对话框可供重用。$QTDIR/examples/dialogs/standarddialogs（如图 9.9 所示）使用了其中大部分。

