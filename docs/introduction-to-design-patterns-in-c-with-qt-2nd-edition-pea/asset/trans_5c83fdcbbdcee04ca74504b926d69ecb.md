
要演示输入掩码的使用，我们提供了一个简短的应用程序，允许用户指定输入掩码的字符，然后查看输入是如何被限制的。示例 14.1 显示了类定义。

### 示例 14.1 src/validate/inputmask/masktestform.h

```
[ . . . ]
class MaskTestForm : public QWidget {
 Q_OBJECT
public:
 MaskTestForm();
public slots:
 void showResult();
 void installMask();
 void again();
private:
 QLineEdit* m_InputMask;
 QLineEdit* m_StringEntry;
 QLabel* m_Result;
 void setupForm();
};
[ . . . ]
```

在示例 14.2 中，我们实现了该类。

### 示例 14.2 src/validate/inputmask/masktestform.cpp

```
[ . . . ]
MaskTestForm::MaskTestForm() : m_InputMask(new QLineEdit),
 m_StringEntry(new QLineEdit), m_Result(new QLabel) {
 setupForm();
 move(500, 500); /*Start in mid screen (approx. */
}

void MaskTestForm::setupForm() {
 setWindowTitle("Mask Test Demo");
 QPushButton* againButton = new QPushButton("Another Input Mask", this);
 QPushButton* quitButton = new QPushButton("Quit", this);
 QFormLayout *form = new QFormLayout(this);
 form->addRow("Mask String:", m_InputMask);
 form->addRow("Test Input: ", m_StringEntry);
 form->addRow("Result:", m_Result);
 connect(m_InputMask, SIGNAL(returnPressed()),
 	this, SLOT(installMask()));
 connect(m_StringEntry, SIGNAL(returnPressed()),
 	this, SLOT(showResult()));
{ . . . }
void MaskTestForm::installMask() {
	m_StringEntry->setInputMask(m_InputMask->text());
}
{ . . . }
```

图 14.1 显示了运行中的应用程序截图。

![](img/12fdd2321a174fc4308428425c32fe0d_467_0.png)

图 14.1 输入掩码

### 14.1.1 练习：输入掩码

- 1. 构建并运行 MaskTestForm 应用程序，并使用它来探索以下 inputMask 值：

  - a. AV99e77

  - b. \AV99e77

- 2. 提供一个接受以下内容的输入掩码（并使用表单测试你的答案）：

  - a. 仅接受格式为 123-45-6789 的有效社会安全号码

  - b. 仅接受格式为 2K3 Y4W（数字和字母交替）的加拿大邮政编码

  - c. 仅接受格式为 02114-5678 的美国 Zip+4 代码

  - d. 仅接受格式为 (234)345-4567 的美国电话号码

  - e. 仅接受格式为 1-123-234-5678 的美国电话号码

- 3. 你能否使最后一种美国电话号码格式开头的 1- 成为可选的（即，也接受像 123-456-5678 这样的电话号码）？

### 14.2 验证器

验证器是可以附加到输入小部件（如 QLineEdit、QSpinBox 和 QComboBox）上的对象，用于提供检查用户输入的通用框架。Qt 有一个名为 QValidator 的抽象类，它为所有内置和自定义验证器建立了接口。

QValidator 的两个具体子类可用于数值范围检查：QIntValidator 和 QDoubleValidator。还有一个具体子类可用于使用指定的正则表达式验证字符串。我们将在下一节讨论正则表达式。

QValidator::validate() 是一个纯虚方法，返回以下枚举值之一：

- 无效—表达式不满足所需条件，进一步输入也无济于事。

- 中间—表达式不满足所需条件，但进一步输入可能产生可接受的结果。

- 可接受—表达式满足所需条件。

其他成员函数允许设置 validate() 使用的值（例如，范围限制）。

通常，一个正常工作的验证器不会允许用户输入会导致其返回 Invalid 值的数据。

示例 14.3 是一个简短的工学薪资计算器应用程序，使用了两个数值验证器。它从用户那里获取一个 int 和一个 double，并显示它们的乘积。当用户按下 Enter 键时，会计算并显示总薪酬。

### 示例 14.3 src/validate/numvalidate/inputform.h

```
[ ... ]
class InputForm : public QWidget {
Q_OBJECT
public:
InputForm(int ibot, int itop, double dbot, double dtop);
public slots:
void computeResult();
private:
void setupForm();
int m_BotI, m_TopI;
double m_BotD, m_TopD;
QLineEdit* m_IntEntry;
QLineEdit* m_DoubleEntry;
QLabel* m_Result;
};
[ . . . ]
```

在示例 14.4 中，验证器在构造函数中用范围值初始化，并在 setupForm() 函数中分配给各自的输入小部件。

### 示例 14.4 src/validate/numvalidate/inputform.cpp

```
[ . . . ]
InputForm::InputForm(int ibot, int itop, double dbot, double dtop) :
m_BotI(ibot), m_TopI(itop), m_BotD(dbot), m_TopD(dtop),
m_IntEntry(new QLineEdit(0)),
m_DoubleEntry(new QLineEdit(0)),
m_Result(new QLabel(0))
{
setupForm();
move(500, 500); /*Start in mid screen (approx. */
}

void InputForm::setupForm() {
[ . . . ]
QIntValidator* iValid(new QIntValidator(m_BotI, m_TopI, this));
QDoubleValidator*
dValid(new QDoubleValidator(m_BotD, m_TopD, 2, this));
m_IntEntry->setValidator(iValid);
m_DoubleEntry->setValidator(dValid);
connect(m_IntEntry, SIGNAL(returnPressed()),
this, SLOT(computeResult()));
connect(m_DoubleEntry, SIGNAL(returnPressed()),
this, SLOT(computeResult()));
}
[ . . . ]
```

运行中的程序如图 14.2 所示。

### 14.2.1 练习：验证器

- 1. 构建并运行 *工学薪资计算器* 应用程序。尝试在第一个 LineEdit 中输入非 *整数* 值，或在第二个 LineEdit 中输入非 *浮点数* 值。

- 2. 对于每个 LineEdit，找出当你尝试输入超出范围的值时会发生什么。例如，每小时 3 美元、工作 2 小时的总薪酬是多少？

![](img/12fdd2321a174fc4308428425c32fe0d_470_0.png)

图 14.2 工学计算器

### 14.3 正则表达式

**正则表达式**是验证输入、从输入中提取数据以及搜索和替换的强大工具。正则表达式（**regexp**，或简称 **regex**）使用用于模式匹配的形式语言，描述字符串组成方式的约束。

正则表达式最初在 *vi*、*emacs*、*awk*、*sed* 和 POSIX 标准库等工具中可用。Perl 是第一个将正则表达式紧密集成到语言中的主流编程语言，以至于许多人第一次学习正则表达式。对 Perl 所识别的正则表达式版本进行了许多增强。这些增强构成了所谓的 Perl 风格 *扩展* 正则表达式的一部分。这些扩展正则表达式在 Java 和 Python 中也可用。C++0x 和 boost 也提供 C++ 正则表达式工具。

Qt 提供 `QRegExp`，它实现了 Perl 风格 *扩展* 正则表达式语言的大部分。

### 14.3.1 正则表达式语法

与字符串类似，正则表达式是一系列字符；然而，并非所有字符都按字面意思理解。例如，虽然正则表达式中的 `‘a’` 会匹配目标字符串中的 `‘a’`，但字符 `‘.’` 会匹配任何字符。这里 `‘.’` 被称为元字符。另一个常见的元字符是 `'*'`，用于指示目标字符串中可能存在零个或多个前面的字符。例如，`'*a*'` 会匹配任意数量的 `'a'`（包括零个）连续出现。有多种不同的元字符，如下所示。

以下是一些最常用的元字符。

### 1. 特殊字符

- .（点号匹配任何字符）

- \n（匹配换行符）

- \f（匹配换页符）

- \t（匹配制表符）

- \xhhhh（匹配代码为十六进制数 hhhh（范围 0x0000 到 0xFFFF）的 Unicode 字符）

### 2. 限定符——指定匹配表达式中前面字符（或组）可出现次数的修饰符。

- +（1 次或多次出现）

- ?（0 次或 1 次出现）

- *（0 次或多次出现）

- {i,j}（至少 i 次但不超过 j 次出现）

### 3. 字符集——匹配表达式中指定位置字符的允许值集合。有几个预定义的字符集：

- \s（匹配任何空白字符）

- \S（匹配任何非空白字符）

- \d（匹配任何数字字符：0 到 9）

- \D（匹配任何非数字字符）

- \w（匹配任何“单词”字符；即，任何字母、数字或下划线 _）

- \W（匹配任何非单词字符）

字符集也可以在方括号中指定：

- [AEIOU]（匹配字符 A、E、I、O 或 U 中的任何一个）

- [a-g]（连字符使其成为从 a 到 g 的范围）

- [^xyz]（匹配除 x、y 和 z 以外的任何字符）
