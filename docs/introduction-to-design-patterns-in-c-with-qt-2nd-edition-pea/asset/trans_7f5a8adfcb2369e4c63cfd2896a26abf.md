

![](img/12fdd2321a174fc4308428425c32fe0d_322_0.png)

### 图 9.9 标准对话框

## 9.4 表单布局

有时，您需要使用自定义输入字段创建自己的对话框。图 9.10 中的对话框显示了嵌套在 QVBoxLayout 内的 QFormLayout。它从用户那里获取 QString、QDate 和 QColor。您可以使用 QLayout 类型的对象将小部件组织成网格、嵌套行或列，或表单。

QFormLayout 类旨在简化表单的创建，无论是手动创建还是使用 Designer。它创建两列：一列用于固定大小的标签，另一列用于可变大小的输入小部件。以下是 InputForm 的类定义。

![](img/12fdd2321a174fc4308428425c32fe0d_323_0.png)

### 图 9.10 QFormLayout 示例

### 示例 9.2 src/layouts/form/inputform.h

```
#ifndef INPUTFORM_H
#define INPUTFORM_H

#include <QDialog>

class QLineEdit;
class QDateEdit;
class QPushButton;
class QDialogButtonBox;

class InputForm : public QDialog {
    Q_OBJECT

public:
    explicit InputForm(QWidget* parent = 0);
    void updateUi();

protected slots:
    void accept();
    void chooseColor();

private:
    QColor m_color;
    QLineEdit* m_name;
    QDateEdit* m_birthday;
    QPushButton* m_colorButton;
    QDialogButtonBox* m_buttons;
};

#endif // INPUTFORM_H
```

示例 9.3 显示了 InputForm 构造函数中的一些行。每次调用 addRow() 都会在一行代码中将一个输入小部件及其对应的 QLabel 添加到布局中。不需要显式构造 QLabel。

### 示例 9.3 src/layouts/form/inputform.cpp

```
{ . . . }
m_name = new QLineEdit;
m_birthday = new QDateEdit;
m_birthday->setDisplayFormat("dd/MM/yyyy");
m_colorButton = new QPushButton(tr("Choose"));
m_colorButton->setAutoFillBackground(true);
m_buttons = new QDialogButtonBox(QDialogButtonBox::Ok |
QDialogButtonBox::Cancel);
QVBoxLayout* vbox = new QVBoxLayout;
QFormLayout* layout = new QFormLayout;
layout->addRow(tr("Name*"), m_name);
layout->addRow(tr("Birthdate*"), m_birthday);
layout->addRow(tr("Favorite Color*"), m_colorButton);
vbox->addLayout(layout);
vbox->addWidget(m_buttons);
Q_ASSERT(vbox->parent() == 0);
Q_ASSERT(m_birthday->parent() == 0);
setLayout(vbox);
Q_ASSERT(vbox->parent() == this);
Q_ASSERT(m_birthday->parent() == this);
```

- 1 在一行中创建/添加 QLabel 和输入小部件。
- 2 这是我们将一个布局嵌套到另一个布局中的方式。
- 3 重新设置先前已布局小部件的父对象。

您可以使用 QDialogButtonBox 向用户展示标准按钮。这保证了它们每次都以相同的顺序显示。这还使得对话框可以在不同平台的不同位置显示，具体取决于屏幕的样式和尺寸。

表单中各种小部件的父对象不需要设置。它们都被添加到各种布局中，这些布局构成了以 vbox 为根的组件树。调用 setLayout(vbox) 将 vbox 的父对象设置为宿主 InputForm 对象。它还将添加到 vbox 各个子布局中的所有 QWidget 重新设置父对象为 vbox 的父对象（再次，即宿主 InputForm）。该语句上方和下方的 Q_ASSERTS 验证了这一点。

## 9.5 图标、图像和资源

您可以使用图形图像为应用程序增加视觉冲击力。在本节中，我们将展示如何构建包含图形图像的应用程序或库。

Qt 使项目能够使用二进制资源，例如图像、声音、图标、某种奇特字体中的文本等等。此类资源通常存储在磁盘上的单独二进制文件中。将二进制依赖项纳入实际项目的优势在于，可以使用不依赖本地文件系统的路径来寻址它们，并且它们会随可执行文件自动部署。

Qt 提供了至少两种获取标准图标的方法。一种来自桌面样式：QStyle::standardIcon()，另一种来自可插拔图标主题：QIcon::fromTheme()。但您可能希望从其他来源使用其他图标。

下一个示例展示了如何创建和重用包含图像的库——每张扑克牌一张图像。

第一步是在资源集合文件（一个扩展名为 .qrc 的 XML 文件）中列出要使用的二进制文件。这里显示了 libcards2 中资源文件的一部分：

```
<!DOCTYPE RCC>
<RCC version="1.0"><qresource>
<file alias="images/qh.png">images/qh.png</file>
<file alias="images/qd.png">images/qd.png</file>
<file alias="images/jc.png">images/jc.png</file>
<file alias="images/js.png">images/js.png</file>
[...]
</qresource>
</RCC>
```

> **提示**
> 
> 例如，**QtCreator**（诺基亚开源的基于 Qt 的 IDE）是 .qrc 文件的编辑器，如图 9.11 所示。您可以使用 GUI 表单和文件选择器创建新的（或编辑现有的）资源文件，添加或修改资源，以确保它们包含所需内容。
> 
> 前提是 .qrc 文件已添加到您的 .pro 文件中，并且您正在使用 QtCreator，您可以从任何可设置为资源的属性的属性编辑器中的 [...] 按钮访问资源。

qrc 是一种 XML 文件格式，由 QtCreator 和 rcc（Qt 的资源编译器）使用，通常由 <qresource> 标签括起来的 <file> 元素列表组成。每个 <file> 元素包含一个相对路径和一个可选的文件别名。

![](img/12fdd2321a174fc4308428425c32fe0d_326_0.png)

### 图 9.11 QtCreator 资源编辑器

在项目文件中添加一行 RESOURCES，包含每个 qresource 文件的名称，如示例 9.4 所示。

### 示例 9.4 src/libs/cards2/cards2.pro

```
include (../lib.pri)

TEMPLATE = lib
QT += gui

# For locating the files.
RESOURCES = cards2.qrc
SOURCES += cardpics.cpp \
card.cpp
HEADERS += cardpics.h \
card.h \
cards_export.h

win32 {
DEFINES += CARDS_DLL
}
```

构建此项目时，rcc 会生成一个名为 cards2_qrc.cpp 的额外文件，其中包含在 C++ 中定义的字节数组。此文件会被编译并链接到项目二进制文件（可执行文件或库）中，而不是原始卡片图像文件。DESTDIR 行指定 libcards2 的共享对象文件将位于 $CPPLIBS 中，与您构建的其他库一起。

将所需的二进制数据文件作为资源附加到项目中，可以使项目更加健壮。源代码不需要为资源文件使用不可移植的路径名。要引用存储为资源的文件，可以使用 .rcc 文件中建立的别名，并加上前缀 :/。然后每个资源（对 Qt 而言）都似乎位于以 :/ 为根的私有虚拟文件系统中。然而，这些好处是有代价的。可执行文件更大，程序需要更多内存。

在 libcards2 中，有一个名为 CardPics 的类，它以方便的方式提供卡片的 QImage。示例 9.5 显示了一些使用这种路径格式创建的图像。

### 示例 9.5 src/libs/cards2/cardpics.cpp

```
[ ... ]
const QString CardPics::values="23456789TJQKA";
const QString CardPics::suits="ccdh";

CardPics::CardPics(QObject* parent) : QObject( parent) {
    foreach (QChar suit, suits) {
        foreach (QChar value, values) {
            QString card = QString("*1%2").arg(value).arg(suit);
            QImage image(fileName(card));
            m_images[card] = image;
        }
    }
}

QString CardPics::fileName(QString card) {
    return QString(":/Images/a1.png").arg(card);
}

QImage CardPics::get(QImage card) const {
    return m_images.get(QImage card.value().toLower(), QImage());
}

[ ... ]
```

- 1 来自资源

有三个 Qt 类有助于图像处理。

- QImage—专为离屏操作、输入和输出操作以及直接像素访问而设计
- QPixmap—专为在屏幕上绘制而设计和优化。仅在主线程中使用
- QIcon—专为缓存在视频内存中并频繁使用而设计，仅在主线程中使用
- QPicture—存储绘制操作，而不是实际的位图图像

在 libcards2 中，每个 QImage 都从资源预先构建并添加到 CardPics 中，以便通过 get() 函数快速访问。

## 9.6 小部件布局

小部件可以弹出到屏幕上，例如对话框，也可以成为较大窗口的一部分。无论何时，当您想在较大的小部件内排列较小的小部件时，都必须使用布局。布局是一个属于（即是）恰好一个小部件子对象的对象。它的唯一职责是组织其所有者子小部件所占用的空间。

虽然每个小部件都有 setGeometry() 函数，可用于设置其大小和位置，但在窗口应用程序中很少使用绝对大小和定位，因为它们会给设计带来不希望的僵硬性。通过使用布局，可以相当自然地实现按比例调整大小、分割器、需要时的滚动条以及视觉空间的灵活排列。

指定小部件在屏幕上显示方式的过程包括将屏幕划分为区域，每个区域由一个 QLayout 控制。布局可以按以下方式排列其小部件：

- 垂直 (QVBoxLayout)
- 水平 (QHBoxLayout)
- 网格 (QGridLayout)
- 表单 (QFormLayout)
- 堆叠（任一时刻仅一个小部件可见）(QStackedLayout)

