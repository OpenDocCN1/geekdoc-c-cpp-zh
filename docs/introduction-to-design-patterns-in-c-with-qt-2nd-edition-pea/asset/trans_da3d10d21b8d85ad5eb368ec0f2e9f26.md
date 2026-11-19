


- 4. 最后七位数字将按 2 + 2 + 3 排列。
- 5. 确保用户输入的电话字符串符合正则表达式，并从中提取适当的组件。返回格式正确的电话字符串。
- 6. 反复询问，直到获得有效号码。
- 7. 删除所有破折号、空格、括号等等。

在像这样的基于流的程序中，QRegExp 在用户输入并按下回车键后会检查用户的完整响应。无法阻止用户将不适当的字符输入到输入流中。

## 14.3.3 练习：正则表达式

- 1. 许多操作系统都自带一个相当不错的单词列表，各种程序使用它来检查拼写。在 *nix 系统上，单词列表通常（至少间接地）命名为 words。你可以在 *nix 系统上输入以下命令来定位该文件：

```
locate words | grep dict
```

将此命令的输出通过 grep 管道传输，可将输出缩减为仅包含字符串 "dict" 的行。

定位系统单词列表文件后，编写一个程序，从文件中读取行，并使用合适的正则表达式（如果不可能，则使用其他方法），显示所有满足以下条件的单词：

  - a. 以一对重复字母开头
  - b. 以 "gory" 结尾
  - c. 包含多于一对重复字母
  - d. 是回文
  - e. 由严格按字母顺序递增排列的字母组成（例如，knot）

如果在系统上找不到这样的合适单词列表，可以使用源代码包中的文件 src/downloads/canadian-english-small。2 如果尚未解压，需要使用命令 gunzip canadian-english-small.gz 将其解压。

- 2. 编写一个程序，使用正则表达式从 HTML 文件中提取超链接。超链接如下所示：

`<a href="http://www.web.www/location/page.html">The Label</a>`

对于输入文件中遇到的每个超链接，仅打印 URL 和标签，两者之间用制表符分隔。

请记住，可选空白字符可能出现在前面示例模式的不同部分。在包含超链接的各种不同网页上测试程序，并验证程序确实能捕获所有链接。

- 3. 你刚刚换了公司，想要重用之前为前公司编写的一些开源代码。现在需要重命名源代码中的所有数据成员。前公司希望数据成员命名如下：mVarName。然而，你的新公司希望它们命名如下：m_varName。使用 QDirIterator，并在每个访问文件的文本中执行替换，以便所有数据成员都符合新公司的编码标准。

## 14.4 正则表达式验证

类 QRegExpValidator 使用 QRegExp 来验证输入字符串。示例 14.7 展示了一个包含 QRegExpValidator 和一些输入小部件的主窗口类。

### 示例 14.7 src/validate/regeval/inputform.h

```
[ . . . ]

class RinpForm : public QWidget {
    Q_OBJECT

public:
    explicit RinpForm(QWidget* parent=0);
    void setupForm();

public slots:
    void computeResult();

private:
    QLineEdit* m_PhoneEntry;
    QLabel* m_PhoneResult;
    QString m_Phone;
    static QRegExp s_PhoneFormat;
};
[ . . . ]
```

我们从示例 14.6 借用了一个正则表达式，并用它来初始化示例 14.8 中的静态 QRegExp。程序从用户处获取电话号码，仅在号码有效时才显示它。请注意，参考第 14.1.1 节问题 3 [438] 中提出的问题，美国电话号码的初始 1- 是可选的。

### 示例 14.8 src/validate/regeval/inputform.cpp

```
[ . . . ]
QRegExp RegExpValidator::s_PhoneFormat(
    "\\([\\?2-1\\]?\\?\\?\\\\(\\d{3,3}\\)\\\\?\\\\|\\s-?\\\\(\\d{3,3}\\)\\\\|\\s-?\\\\(\\d{4,4}\\)"
);
RegExpForm::RegExpForm(QWidget* parent)
: QWidget(parent),
  m_PhoneEntry(new QLineEdit()),
  m_PhoneResult(new QLabel)
{
    setupForm();
    move(500, 500); /*Start in mid screen (approx). */
}

void RegExpForm::setupForm()
{
    [ . . . ]
    QRegExpValidator*
        phoneValid(new QRegExpValidator(s_PhoneFormat, this));
    m_PhoneEntry->setValidator(phoneValid);
    connect(m_PhoneEntry, SIGNAL(returnPressed()),
            this, SLOT(computeResult()));
}

void RegExpForm::computeResult()
{
    QString m_Phone = m_PhoneEntry->text();
    if (s_PhoneFormat.exactMatch(m_Phone)) {
        QString areacode = s_PhoneFormat.cap(2);
        QString exchange = s_PhoneFormat.cap(3);
        QString number = s_PhoneFormat.cap(4);
        m_PhoneResult->setText(QString("%1 %2-%3")
            .arg(areacode).arg(exchange).arg(number));
    }
}
[ . . . ]
```

QRegExpValidator 不允许输入会导致 Invalid 结果的字符。图 14.4 显示了运行中程序的屏幕截图。

![](img/12fdd2321a174fc4308428425c32fe0d_481_0.png)

图 14.4 电话号码验证器

QValidator 类提供了一种强大的机制来验证输入数据。Qt 提供了两个数值范围验证器和一个正则表达式验证器。如果无法通过数值范围或正则表达式进行验证，扩展和自定义 QValidator 以满足自定义条件并不困难。

## 14.5 子类化 QValidator

当验证用户输入的要求超出简单的数值范围检查或正则表达式验证时，可以通过从 QValidator 派生来定义自己的验证器类。对于下一个示例，我们将回文定义为忽略大小写、空白和标点符号后，正向和反向读取都相同的字符串。不幸的是，单个正则表达式无法确定任意大小的字符串是否为回文。示例 14.9 展示了 Palindrome，这是一个可用于验证给定字符串是否为回文的 QValidator。

### 示例 14.9 src/validate/palindrome/palindrome.h

```
#include <QValidator>
#include <QString>
class Palindrome : public QValidator {
Q_OBJECT
public:
explicit Palindrome(QObject* parent = 0);
QValidator::State validate(QString& input, int&) const;
};
```

QValidator 类有一个必须重写的方法 validate()，如示例 14.10 所示。它会创建给定字符串的小写副本 inpStr，并从中删除所有空白和标点符号。然后，它将 inpStr 与字符串 revStr 进行比较，revStr 包含相同的字符但顺序相反。

### 示例 14.10 src/validate/palindrome/palindrome.cpp

```
[ . . . ]
QValidator::State Palindrome::validate(QString& str, int& ) const {
    QString inpStr(str.toLower());
    QSkip skipchars("^_.,; :\\t");
    foreach(QChar ch, skipchars)
        inpStr = inpStr.remove(ch);    1
    QString revStr;    2
    for(int i=inpStr.length(); i > 0; --i)
        revStr.append(inpStr[i-1]);
    if(inpStr == revStr)
        return Acceptable;
    else
        return Intermediate;
}
```

- 1. 可以使用正则表达式更快地完成此操作。
- 2. 令人惊讶的是没有 reverse() 函数。

示例 14.11 定义了一个包含 QLineEdit 的小部件，用于测试验证器。

### 示例 14.11 src/validate/palindrome/palindromeform.h

```
[ . . . ]
class PalindromeForm : public QWidget {
    Q_OBJECT
public:
    PalindromeForm(QWidget* parent=0);
    QString getPalindrome();
public slots:
    void showResult();
    void again();
private:
    Palindrome* m_Palindrome;
    QLineEdit* m_LineEdit;
    QLabel* m_Result;
    QString m_InputString;
    void setupForm();
}
{ ... }
```

在示例 14.12 中，小部件已设置，并且 QLineEdit 上设置了 Palindrome 验证器。

### 示例 14.12 src/validate/palindrome/palindromeform.cpp

```
{ ... }
PalindromeForm::PalindromeForm(QWidget* parent) : QWidget(parent),
    m_Palindrome(new Palindrome),
    m_LineEdit(new QLineEdit),
    m_Result(new QLabel) {
    setupForm();
}

void PalindromeForm::setupForm() {
    setWindowTitle("Palindrome Checker");
    m_LineEdit->setValidator(m_Palindrome);
    connect(m_LineEdit, SIGNAL(returnPressed()),
            this, SLOT(showResult()));
    { ... }
}

void PalindromeForm::showResult() {
    QString str = m_LineEdit->text();
    int pos(0);
    if (m_Palindrome->validate(str,pos) == QValidator::Acceptable) {
        m_InputString = str;
        m_Result->setText("Valid Palindrome!");
    } else {
        m_InputString = "";
        m_Result->setText("Not a Palindrome!");
    }
}
{ ... }


