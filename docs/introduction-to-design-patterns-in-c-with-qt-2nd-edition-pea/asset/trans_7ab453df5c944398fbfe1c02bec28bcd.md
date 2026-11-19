
以 `drwxr-xr-x` 开头的行是目录。以 `lrwxrwxrwx` 开头的行是符号链接。使用 Google 查找每个共享对象文件为什么有三个符号链接。

## 修复链接器路径

- 使用适当的语法，将 `CPPLIBS` 添加到 shell/环境变量 `LD_LIBRARY_PATH`（*类 Unix*）或 `PATH`（win32）中。
- 创建一个 `projects/tests` 目录。这是您可以存放用于测试各种库组件的代码的地方。
- 运行随 libs 压缩包附带的测试应用程序。它们位于 `libs/tests` 的子目录中，对应于您构建的库。

> 在 *类 Unix* 平台上，通常使用 shell 脚本来定义环境变量。示例 7.3 展示了一个处理此任务的 bash shell 脚本。

### EXAMPLE 7.3 src/bash/env-script.sh

```
export CPPLIBS=$HOME/cop/projects/libs
export LD_LIBRARY_PATH=$CPPLIBS
```

注意此脚本中的 bash 语法细节：

- 环境变量 `HOME` 包含您个人“主目录”的绝对路径。您也可以使用波浪号符号 - `~` 来实现此目的。
- 赋值语句左侧的环境变量没有美元符号 `$` 前缀。
- 赋值语句右侧的环境变量必须带有 `$` 前缀。
- 如果环境变量需要成为环境的一部分（而不仅仅是脚本文件的局部变量），则需要使用 `export` 命令。

您可以通过键入以下命令之一来运行此脚本：

```
source env-script.sh
or
. env-script.sh
```

注意第二个版本开头的点（.）。在 bash shell 中，点等同于 source 命令。

如果要确保这些环境变量在每次启动 shell 时自动设置，可以从 ~/.bashrc 中 source 该脚本，该脚本在每次 bash 启动时自动运行（例如，每次打开终端或控制台时）。

Hamish Whittal 整理了一份关于 Shell 脚本编写的不错的在线指南。14

## 7.3 框架与组件

类的组织不仅限于简单的继承。精心设计的框架使您能够更轻松地查找和重用组件。所有大型软件项目都构建在框架之上，我们将讨论当今使用的一些更流行的框架。

代码重用在现代编程中优先级很高。过去，计算机时间昂贵，而程序员时间相对便宜，但现在情况正好相反。如今，所有软件都是由构建块（本身也是软件片段）构建的。您永远不会从零开始开发应用程序。重新发明和重新实现已由公认专家设计、实现、完善和测试的东西，是对程序员时间的浪费。

框架是一组（通常是大型的）通用（或特定领域）类和约定的集合，旨在提高设计的一致性。框架常用于创建图形应用程序、数据库应用程序或其他复杂的软件。

框架拥有文档齐全的公共 API。API 是对库中公共函数、类和接口的描述。要实现框架，会使用设计模式。使用设计模式进行开发涉及查找相关对象和可能的层次结构。所使用的类和模式都有良好的描述性名称，以便您可以定义一次并在其他地方重用。我们将在 7.3 节中简要讨论设计模式。

Qt 是许多用于构建跨平台应用程序的可重用组件的开源面向对象框架之一。其他值得了解的有：

- boost¹⁵—一个开源的跨平台 C++ 实用类库。
- mono¹⁶—Microsoft .NET 的开源实现，即 C# 的 API，构建在 libgtk 之上。
- libgtk, libgtk++—定义 Gnome 桌面、Mozilla、Dia、GAIM、GIMP、Evolution、OpenOffice 以及许多其他开源程序所使用的小部件的库。
- wxWidgets¹⁷—另一个 C++ 跨平台小部件工具包。
- Wt¹⁸—一个类似于 Qt 的框架，用于使用 boost 和 AJAX 构建 Web 应用程序。¹⁹

使用像 Qt 这样的多平台框架，您可以从他人的创造性努力中获得巨大的收益。严格使用 Qt 构建的软件将基于已经由成千上万名程序员在 Windows、Linux 和 Mac OS/X 上测试过的组件。

像 Qt（以及 Gtk++，即跨平台 GNU 工具包）这样的工具包在每个平台上的实现方式不同。这就是为什么基于 Qt 的应用程序在 Linux 上看起来像 KDE 应用程序，而在 Windows 上看起来像 Windows 应用程序。

## 7.4 设计模式

设计模式是面向对象软件设计中常见问题的高效且优雅的解决方案。它们是高级抽象模板，可以应用于特定类型的设计问题。

在他们有影响力的书籍 *设计模式* [Gamma95] 中，Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides（常被亲切地称为“四人组”）分析了 23 种特定模式。每种模式都有专门的章节，描述以下内容：

¹⁵ http://www.boost.org
¹⁶ http://www.mono-project.com/
¹⁷ http://www.wxwidgets.org
¹⁸ http://www.webtoolkit.eu/wt
¹⁹ AJAX 是 Asynchronous JavaScript And XML 的缩写，是一种客户端的 JavaScript 和 XML-rpc 系统，可在网页中提供具有 GUI 行为的列表/树状视图。

- 模式名称。
- 可能应用该模式的问题类型的描述。
- 对设计问题及其解决方案的抽象描述。
- 讨论应用模式时可能出现的结果和权衡。

设计模式用于许多不同的目的。大多数描述如何按职责分离代码。它们分为三类：创建型、结构型和行为型。结构型模式描述如何组织对象并将它们连接起来。行为型模式描述如何组织代码。创建型模式描述如何组织管理对象创建的代码。

“四人组”断言，设计模式是“针对特定上下文中通用设计问题而定制的通信对象和类的描述”。随着您继续使用 Qt 开发应用程序，您将看到几种设计模式的描述和示例。

一些常见的设计模式源于在编目时流行的语言和 API 的局限性方面进行绕道而行。另一方面，像 Python 这样的现代动态语言已经内置支持几种设计模式，因此在您自己的软件中实现它们是学习该语言的自然好处。Qt 也是如此。您将使用几个实现特定设计模式的 Qt 类。

### 7.4.1 序列化器模式：QTextStream 和 QDataStream

### 序列化器模式

序列化器是仅负责读取或写入对象的对象。Qt 提供了用于读写人类可读文件的 QTextStream，以及用于读写结构化二进制数据的 QDataStream。这些类是 C++ 和 Qt 中序列化器模式的实现。[Martin98]

使用 QDataStream，已经可以序列化和反序列化所有 QVariant 支持的类型，包括 QList、QMap、QVector 等。20 使用 QTextStream 时，如果您希望提取（>>）运算符能够处理自定义类型上插入（<<）运算符的输出，则必须为字符串类型定义适当的字段和记录分隔符，并使用示例数据正确编写和测试运算符。

因为这些流可以从任何 QIODevice 创建，并且还有许多其他 Qt 类使用 QIODevice 进行通信，因此您的运算符可以通过网络、管道或数据库发送对象。

示例 7.4 显示了 MetaDataValue 类（用于存储歌曲元数据的类）的输入/输出运算符函数的友元声明。这些运算符不是成员函数，因为左操作数是 QDataStream 或 QTextStream，这些类无法修改。此外，这些运算符不应是 MetaDataValue 的成员函数，因为序列化器模式的理念是将 I/O 代码与类本身分离。METADATAEXPORT 宏有助于在 Windows 平台上重用此代码。21

### EXAMPLE 7.4 src/libs/metadata/metadatavalue.h

```
[ ... ]
class METADATAEXPORT MetaDataValue {
public:
    friend METADATAEXPORT QTextStream& operator<< (QTextStream& os,
        const MetaDataValue& mdv);
    friend METADATAEXPORT QTextStream& operator>> (QTextStream& is,
        MetaDataValue& mdv);
    friend METADATAEXPORT QDataStream& operator<< (QDataStream& os,
        const MetaDataValue& mdv);
    friend METADATAEXPORT QDataStream& operator>> (QDataStream& is,
        MetaDataValue& mdv);
    friend METADATAEXPORT bool operator==(const MetaDataValue&,
        const MetaDataValue&);
[ ... ]
    virtual QString fileName() const ;
    virtual Preference preference() const ;
    virtual QString genre() const ;
    virtual QString artist() const ;
    virtual QString albumFile() const ;
```
