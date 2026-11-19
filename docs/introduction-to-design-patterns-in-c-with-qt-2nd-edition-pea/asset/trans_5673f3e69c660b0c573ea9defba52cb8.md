

图 10.10 显示了在对其应用了 AdjustColors 和两种 MirrorPixels 操作后的不幸场景。

![](img/12fdd2321a174fc4308428425c32fe0d_377_0.png)

## 图 10.10 撤销演示屏幕

UndoMainWin 类派生自 QMainWindow 并使用 QUndoStack。默认情况下，QtCreator 将 Ui 类作为指针成员嵌入到 UndoMainWin 中。在示例 10.13 中，私有槽最初是 QtCreator 在我们对设计器中的小部件和操作使用“转到槽”功能时生成的存根。

## 示例 10.13 src/undo-demo/undomainwin.h

```
#ifndef UNDOMAINWIN_H
#define UNDOMAINWIN_H

#include <QMainWindow>
#include <QUndoStack>

class QWidget;
class QLabel;
class QImage;
class QEvent;
namespace Ui {
class UndoMainWin;
}

class UndoMainWin : public QMainWindow {
Q_OBJECT
public:
explicit UndoMainWin(QWidget* parent = 0);
~UndoMainWin();

public slots:
void displayImage(const QImage& img);

private:
Ui::UndoMainWin* ui;
QLabel* m_ImageDisplay;
QImage m_Image;
QUndoStack m_Stack;

private slots:
void on_redoButton_clicked();
void on_openButton_clicked();
void on_actionAdjust_Color_triggered();
void on_actionUndo_The_Last_Action_triggered();
void on_actionHorizontal_Mirror_triggered();
void on_actionVertical_Mirror_triggered();
void on_actionQuit_triggered();
void on_actionSave_triggered();
void on_actionClose_triggered();
void on_saveButton_clicked();
void on_quitButton_clicked();
void on_adjustColorButton_clicked();
void on_undoButton_clicked();
void on_verticalMirrorButton_clicked();
void on_horizontalMirrorButton_clicked();
void on_actionOpen_triggered();
};

#endif // UNDOMAINWIN_H
```

在示例 10.14 中，您可以看到 QtCreator 用来将各部分连接在一起的实现风格。还要注意示例 10.13 中列出的私有槽的紧凑补全。

QImage 针对像素操作进行了优化。QPixmap 使用视频内存，是各种小部件用于需要在屏幕上显示的图像的类。如前所述，您可以将 QImage 转换为 QPixmap 并在 QLabel 中显示它。

## 示例 10.14 src/undo-demo/undomainwin.cpp

```
[ ... ]
#include "image-manip.h"
#include "ui_undomainwin.h"
#include "undomainwin.h"

UndoMainWin::UndoMainWin(QWidget *parent)
: QMainWindow(parent), ui(new Ui::UndoMainWin),
  m_ImageDisplay(new QLabel(this)), m_Image(QImage()) {
  ui->setupUi(this);
  m_ImageDisplay->setMinimumSize(640,480);
}

UndoMainWin::~UndoMainWin() {
  delete ui;
}

void UndoMainWin::displayImage(const QImage &img) {
  m_ImageDisplay->setPixmap(QPixmap::fromImage(img));
}

void UndoMainWin::on_actionOpen_triggered() {
  m_Image.load(QFileDialog::getOpenFileName());
  displayImage(m_Image);
}

void UndoMainWin::on_horizontalMirrorButton_clicked() {
  MirrorPixels* mp = new MirrorPixels(m_Image, true);
  m_Stack.push(mp);
  displayImage(m_Image);
}

void UndoMainWin::on_adjustColorButton_clicked() {
    double radj = ui->redSpin->value(), gadj = ui->greenSpin->value(),
           badj = ui->blueSpin->value();
    AdjustColors *ac = new AdjustColors(m_Image, radj, gadj, badj);
    m_Stack.push(ac);
    displayImage(m_Image);
}
[ . . . . ]
```

> 它既不是 QObject 也不是子对象，必须显式删除。

## 10.5.1.1 练习：QUndoCommand 和图像操作

向示例 10.11 添加一些其他可撤销的图像操作。以下是一些可尝试的想法：

- 1. 单色——将三色图像转换为带有灰度的单色图像。通过将所有三个颜色分量设置为相同值来生成灰色。不幸的是，如果您只是将图像中所有像素的每个颜色值替换为三个值的平均值，总体效果会使图像看起来太暗。生成可接受灰度图像的标准方法是纠正蓝色被认为比红色“更暗”这一事实。您可以对每个像素应用常用的权重因子来调整每个颜色：redVal *= 0.30, greenVal *= 0.59, blueVal *= 0.11；然后您可以计算该像素的亮度。亮度（或强度）是一个 int，等于三个颜色值的加权平均值。在此情况下，由于您已经对它们进行了加权，因此 luminance = redVal + greenVal + blueVal。最后，将像素的每个三个颜色值替换为亮度。

- 2. 负片——将三色图像转换为其负片。为此，只需将每个颜色值 v 替换为 255 – v。

- 3. 打乱颜色——对于每个像素，置换颜色值，使红色值获得原始蓝色值，绿色值获得原始红色值，蓝色值获得原始绿色值。

7 例如，http://tinyurl.com/ydpjyk 讨论亮度。

- 4. 三色——对于每个像素，计算其颜色强度（三种颜色的平均值）ci。如果 ci 低于 85，则将其红色和蓝色值减为 0。如果 ci 为 85 或更高但低于 170，则将其蓝色和绿色值减为 0。如果 ci 为 170 或更高，则将其红色和绿色值减为 0。

- 5. 边缘曝光——对于每个像素，将其颜色强度与下方像素的颜色强度进行比较。如果差值的绝对值超过阈值（作为参数提供），则将其颜色设置为黑色（所有三个颜色值均为 0）；否则将其颜色设置为白色（所有三个颜色值均为 255）。

## 10.6 tr() 和国际化

如果您编写的程序可能被翻译成另一种语言（**国际化**），Qt Linguist 和 Qt 翻译工具已经解决了如何组织以及将翻译字符串放在哪里的问题。为了准备代码以进行翻译，您可以使用 `QObject::tr()` 将应用程序中任何可翻译的字符串包围起来。当用作非静态函数时，它使用 `QMetaObject` 提供的对象类名作为“上下文”来对翻译字符串进行分组。

`tr()` 服务于两个目的：

- 1. 它使 Qt 的 lupdate 工具能够提取所有可翻译的字符串文字。

- 2. 如果可用翻译，并且已选择语言，则该函数返回翻译后的字符串。

如果没有可用翻译，`tr()` 返回原始字符串。

**注意**

重要的是，每个可翻译字符串确实完全位于 `tr()` 函数内部，并且在编译时可提取。对于带有参数的字符串，请使用 `QString::arg()` 函数将参数放入翻译字符串中。例如：

```
statusBar()->message(tr("%1 of %2 complete. progress: %3%")
.arg(processed).arg(total).arg(percent));
```

这样，在语言改变单词/思想顺序的情况下，翻译可以将参数放在不同的顺序中。

以下工具用于翻译：

- 1. lupdate—扫描设计器 .ui 文件和 C++ 文件中的可翻译字符串。生成 .ts 文件。

- 2. linguist—编辑 .ts 文件并使用户能够输入翻译。

- 3. lrelease—读取 .ts 文件并生成 .qm 文件，应用程序使用这些文件加载翻译。

有关如何使用这些工具的更多详细信息，请参阅 linguist 手册。

## 10.7 练习：主窗口和操作

- 1. 编写一个文本编辑器应用程序，以 QTextEdit 作为其中心小部件。

- 在窗口标题中显示文件名以及是否有更改需要保存。

- 文件菜单：添加打开、另存为和退出操作。

- 帮助菜单：添加关于和关于 Qt 操作

- 如果有更改需要保存，请要求用户确认退出。

- 2. 编写一个应用程序，允许用户从磁盘中选择并打开文本（或富文本）文件，并通过滚动查看其内容。滚动视图一次应至少显示十行。

它还应允许用户在该文件中搜索字符串。如果找到该字符串，则包含它的行应出现在滚动视图中，以便用户可以看到它在文件中的上下文。如果未找到，则应在状态栏中显示适当的消息。

用户应单击按钮来搜索搜索字符串的下一个出现或上一个出现。

还应该有一个关闭按钮，它从显示中删除文件并邀请用户选择另一个文件或退出。

图 10.11 是一个可能解决方案的屏幕截图。两个菜单包含复制所有推按钮的操作，除了清除搜索（它只是清除搜索文本）。

