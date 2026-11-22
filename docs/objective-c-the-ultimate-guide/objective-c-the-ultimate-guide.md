# Objective-C 终极指南





## 致父亲

![](img/71198cb7d44aaff73322e67f971b537e_6_0.png)

## 关于作者

Sufyan bin Uzayr 是一位作家、程序员和企业家，在该行业拥有十多年的经验。他过去撰写过多本书，涵盖从历史到计算机/IT 等多样化主题。

Sufyan 是 Parakozm 的总监，Parakozm 是一家专注于教育科技解决方案的跨国 IT 公司。他还运营着 Zeba Academy，这是一个专注于 STEM 领域的在线学习与教学板块。他精通多种技术，如 JavaScript、Dart、WordPress、Drupal、Linux 和 Python。他拥有多个学位，涵盖管理、IT、文学和政治科学。

Sufyan 是一名数字游民，将时间分配在四个国家之间。他曾在全球众多大学和教育机构生活和任教。Sufyan 对技术、政治、文学、历史和体育浓厚兴趣，在闲暇时，他喜欢给年轻学生教授编程和英语。

了解更多请访问 sufyanism.com

## 致谢

有许多人值得出现在此页，因为没有他们的支持，本书就不会问世。话虽如此，有些名字值得特别提及，我由衷感谢：

- 我的父母，感谢他们为我所做的一切。
- Parakozm 团队，特别是 Divya Sachdeva、Jaskiran Kaur 和 Simran Rao，在书籍撰写过程中提供了大量帮助和支持。
- CRC 团队，特别是 Sean Connelly 和 Danielle Zarfati，确保本书的内容、排版、格式以及其他一切在整个过程中始终完美。
- 本书的审稿人，感谢他们审阅稿件并提供见解和反馈。
- 排版人员、封面设计师、印刷商以及其他所有人，感谢他们在本书开发中的贡献。
- 所有与 Zeba Academy 有关联的人，无论直接还是间接，感谢他们的帮助和支持。
- 广大编程社区，特别是 Web 开发社区，感谢他们所有的辛勤工作和努力。

Sufyan bin Uzayr




# Objective-C 速成课程

## 本章内容

- 什么是 Objective-C
- 主要概念
- 优缺点
- 语法和代码基础
- 补充信息

Objective-C 语言是一种通用的面向对象编程语言，它通过 Smalltalk 风格的消息传递扩展了 C 编程语言。它是 Apple 针对 OS X 和 iOS 操作系统及其相关 API（Cocoa 和 Cocoa Touch）的主要编程语言。本书将引导你采用一种简单实用的方法学习 Objective-C 编程语言。

Objective-C 编程是一种通用编程语言。虽然它不局限于任何特定平台或系统，但可用于构建各种框架。Objective-C 为 C 语言添加了通信功能。

Objective-C 是 Apple 用于 iOS 平台的主要编程语言之一，用于为该平台开发移动应用。作为 C 编程语言的超集，它使开发人员能够更加注重细节，并更好地容纳对象和其他编程语言。

存在众多编程语言。目前需求量大的三种编程语言是：Swift、Objective-C 和 C++。让我们来看看 Objective-C 与其他两种编程语言之间的基本区别：

## Objective-C 特性

Objective-C 在内存管理方面表现出色；有可用的编译器可以将 Objective-C 代码转换为静态代码分析，语言随后利用此分析来区分重要信息与“垃圾”。

理解 Objective-C 最关键的一点是，它是一种非常面向对象的语言。使用这种附加语言，你可以移动图形和修改文件，但理解其局限性对于领会其优势至关重要。

Objective-C 是一种在 20 世纪 80 年代创建的编程语言，保留了许多用于 iOS 特定移动应用开发的功能。虽然尚未出现使 Objective-C 能够在所有平台上使用的突破，但 Objective-C 与 C 及其他用于 iOS 应用的语言兼容。

Objective-C 与 Swift（一种较新的 iOS 编程语言）竞争。关于哪种编程语言能提供更出色的 iOS 移动应用开发效果，存在多种讨论。

## 为何选择 Objective-C？

出于多种原因，选择了 Objective-C 编程语言。首先，它是一种面向对象的语言。面向对象方法对于提供 Cocoa 框架中所见的那种功能是必需的。其次，由于 Objective-C 是 ANSI C 的扩展，现有的 C 应用程序可以转换为使用软件框架，而无需牺牲其创建过程中投入的任何努力。因为 Objective-C 包含 C，所以在使用它时，你可以获得 C 的所有优势。

你可以选择是否使用面向对象编程方法（例如，创建新类）以及何时使用过程式编程技术（定义结构体和一些函数，而不是类）。

此外，Objective-C 是一种非常基础的编程语言。它具有简单、清晰的语法，易于上手。

面向对象编程因其自我意识的词汇和对抽象设计的关注，给新手带来了较高的学习曲线。像 Objective-C 这样结构良好的语言，可能会让成为一名专家级面向对象程序员变得容易得多。

与其他基于 C 的面向对象语言相比，Objective-C 非常动态。为了在运行时使用，编译器会保存大量关于对象本身的信息。编译时做出的决策会推迟到程序执行之后。由于其动态性，Objective-C 程序具有很大的灵活性和强大功能。它提供了其他表面上是面向对象的语言难以获得的两大优势。

Objective-C 采用开放的动态绑定方法，可以实现基本的交互式用户界面设计。消息并不总是由接收器的类或方法名绑定。因此，软件框架可以使用户在运行时做出决策，并为开发人员在设计中提供创造性的自由度。（动态绑定、消息、类和接收器等术语将在本文后面定义。）

动态性允许创建高级开发工具。可以通过运行时系统的接口构建监控、干预并揭示 Objective-C 程序底层结构和活动的工具，该接口提供对运行中应用程序信息的访问。

## Objective-C 与 Swift 的区别

Swift 是 Apple 于 2014 年 6 月推出的编程语言。Objective-C 具有人们从 C 派生语言中所预期的所有缺陷。为了将关键字和类型与 C 类型区分开来，Objective-C 为新关键字添加 @ 前缀。Swift 不基于 C。因此，它可以合并所有 Objective-C 类型和与对象相关的关键字，并提取出其中众多的 @ 符号。

除了其他现代编程语言之外，Swift 代码几乎类似于自然英语。这种可读性使得来自 JavaScript、Java、Python、C# 和 C++ 的现有程序员更容易将 Swift 纳入其工具链，这与 Objective-C 程序员所经历的痛苦体验形成对比。

## Objective-C 与 C++ 的区别

Wilkerson 表示，C++ 于 1979 年推出，旨在将对象和实例方法与原始 C 编程语言相结合。Objective-C 语言的建立基于这样一种信念：面向对象编程对于大型软件项目会更高效、更成功；几位资深专家认为，这就是 C++ 在随后几年中广泛接受的原因。根据编程社区专家的说法，C++ 是用于创建大多数当前桌面应用程序的语言。由于其受欢迎程度，已开发出许多框架和库来扩展 C++，用于高性能图形、音频数字信号处理和用户界面设计等功能。

两种语言都源自 C，但它们是两种完全不同的语言。Objective-C 严重依赖其运行时库来处理继承和多态，而 C 严重依赖编译时选择来进行传输。尽管如此，在 C++ 中，重点通常放在编译时结论上。C++ 是一种中级编程语言，可在包括 Windows、UNIX、Mac OS 等在内的多个跨平台操作系统上运行。相比之下，Objective-C 是一种通用的面向对象编程语言，Apple 在其操作系统和 Cocoa API 等中使用它。

## Objective-C 的优缺点

### 优点

- 与 C++ 和 Objective-C++ 兼容
- 诸如方法交换等有效特性
- 在编写二进制框架时提供更可靠的协助。

### 缺点

- 由于 Objective-C 建立在 C 之上，因此需要命名空间。Objective-C 程序中的所有类必须全局唯一。因此，有一种加前缀的类名做法以避免冲突。这就是为什么我们为 Foundation 框架类拥有 "NS" 前缀，为 UIKit 类拥有 "UI" 前缀的原因。
- 特定指针。
- 能够向 nil 对象发送消息而不崩溃，以及缺乏严格类型，使得识别和解决问题变得更加困难。
- 该语言的语法繁琐且复杂。

## 需要考虑的因素

Objective-C 应用程序开发可以加速，并且是向应用程序添加基于对象功能的绝佳方法。关于这种超集语言有许多重要的注意事项。

维护至关重要；这涉及升级用 Objective-C 开发的应用程序。虽然该语言已有历史，但并未过时。只需进行最少的维护即可保持最新。

由于许多 API 仍需赶上为 Swift 开发的应用程序，因此不需要太多的采用。这表明 Objective-C 可能更容易部署到 iOS 移动应用程序。

对象处理更加简单 Apple 一直致力于构建对象网络。使用 Objective-C，这些对象可以轻松移动。

Objective-C 可能简化所有 Apple iOS 设备（包括智能手机和平板电脑）上的 iOS 移动应用程序。

## Objective-C 概述

Objective-C 支持面向对象编程，以及面向对象开发的四大支柱。

- 封装
- 数据隐藏
- 继承
- 多态

### 示例：

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"hello everyone");
    [pool drain];
    return 0;
}
```





## 基础框架

基础框架拥有大量功能，如下所述。

它包含几种扩展数据类型，例如 NSArray、NSDictionary、NSSet 等。

它拥有用于处理文件、字符串等的大量函数集合。

它拥有 URL 处理函数以及日期格式化、数据处理、错误处理等实用工具。

## 学习 Objective-C

学习 Objective-C 时，需要牢记的关键是专注于原则，而非陷入语言技术细节中。

学习编程语言的目标是成为更好的程序员，或在开发、实现和维护现有系统方面取得更大成功。

## 使用 Objective-C

如前所述，Objective-C 用于 iOS 和 Mac OS X。它拥有庞大的 iOS 用户群和快速增长的 Mac OS X 用户群。而且，由于 Apple 重视质量，这对刚开始学习 Objective-C 的人来说是个好消息。

## Objective-C 环境设置

### 本地环境配置

如果我们想为 Objective-C 编程语言创建自己的环境，必须在计算机上安装文本编辑器和 GCC 编译器。

### 文本编辑器

我们将在此处输入程序。一些编辑器包括 Windows 记事本、OS Edit 命令、Brief、Epsilon、EMACS 以及 vim 或 vi。

在不同操作系统上，文本编辑器的名称和版本可能有所不同。例如，Windows 上将使用记事本，而 Windows 和 Linux 或 UNIX 上则使用 vim 或 vi。

源文件是我们使用编辑器生成的包含程序源代码的文件。Objective-C 源文件通常以“.m”作为扩展名命名。

在开始编程之前，请确保已准备好一个文本编辑器，并且具备足够的知识来开发计算机程序、将其存储在文件中、编译它并最终运行它。

### GCC 编译器

我们程序的源代码写在源文件中，人类可读。在 CPU 按指示运行程序之前，必须将其“编译”为机器代码。

使用此 GCC 编译器将源代码转换为可执行应用程序。我们假设您熟悉编程语言编译器。

GCC 编译器可在各种系统上免费获得，在此处详细介绍了在上述平台上安装它的技术。

### UNIX/LINUX 安装

第一步是安装 gcc 和 gcc Objective-C 软件包。具体操作如下：

```
$ su -
$ yum install gcc
$ yum install gcc-objc
```

使用以下命令配置软件包依赖项：

```
$ yum install make libpng libpng-devel libtiff
libtiff-devel libobjc
libxml2 libxml2-devel libX11-devel libXt-devel
libpng libjpeg-devel
```

下载并安装 GNUstep 以解锁所有 Objective-C 功能。该软件包可通过访问 http://www.gnustep.org/resources/downloads.php 获得。

现在我们必须导航到下载位置，并使用以下命令解包文件：

```
$ tar xvfz gnustep-startup-.tar.gz
```

现在我们必须导航到使用以下命令创建的 GNUstep-startup 文件夹：

```
$ cd gnustep-startup-<version>
```

### 

然后必须配置构建过程。

```
$ ./configure
```

然后可以通过以下命令构建：

```
$ make
```

最终必须通过以下命令创建环境：

```
$ ./usr/GNUstep/System/Library/Makefiles/GNUstep.sh
```

我们有一个名为 helloeveryone.m 的 Objective-C 文件，内容如下：

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
alloc] init];

    NSLog(@"hello everyone");
    [pool drain];
    return 0;
}
```

现在可以通过 cd 进入文件所在位置，然后执行以下步骤来构建和运行 Objective-C 文件（例如 helloeveryone.m）：

```
$ gcc 'gnustep-config --objc-flags'
-I/usr/GNUstep/Local/Library/Libraries
-lgnustep-base helloeveryone.m -o helloeveryone
$ ./helloeveryone
```

### macOS 安装

如果运行的是 Mac OS X，获取 GCC 的最简单方法是下载 Apple 的 Xcode 开发环境并遵循简单的安装说明。安装 Xcode 后，我们将能够使用 GNU C/C++ 编译器。

Xcode 目前可在 https://developer.apple.com/xcode/ 下载。

### Windows 安装

在 Windows 上运行 Objective-C 程序，必须先安装 MinGW 和 GNUStep Core。两者均可在以下网址下载：https://www.gnu.org/software/gnustep/windows/installer.html。

必须先安装 MSYS/MinGW 系统软件包。然后安装 GNUStep Core 软件包，两者都具有自解释的 Windows 设置。

然后，转到“开始” ->“所有程序” ->“GNUStep” ->“Shell”以使用 Objective-C 和 GNUStep。

导航到 helloeveryone.m 文件夹。

可以使用 gcc 编译代码。

```
$ gcc 'gnustep-config --objc-flags'
-L /GNUstep/System/Library/Libraries helloeveryone.m
-o hello -lgnustep-base -lobjc
```

## Objective-C 程序结构

在研究 Objective-C 编程语言的基本构建块之前，让我们先看看一个最小的 Objective-C 程序结构，可在后续章节中作为参考。

### Objective-C“Hello Everyone”示例

简单的 Objective-C 程序包含以下组件：

- 预处理器命令
- 接口
- 实现
- 方法
- 变量
- 语句与表达式
- 注释

考虑一段打印“Hello Everyone.”的简单代码。

```
#import <Foundation/Foundation.h>

@interface SampleClass:NSObject
- (void)sampleMethod;
@end
```

```
@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, Everyone \n");
}
@end
```

```
int main() {
    /* first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc]
        init];
    [sampleClass sampleMethod];
    return 0;
}
```

让我们检查上述代码中的几个组件：

- 代码的第一行 #import <Foundation/Foundation.h> 是一条预处理器指令，指示 Objective-C 编译器在实际编译前导入 Foundation.h 文件。
- 下一行 @interface SampleClass:NSObject 演示了接口创建。它继承了所有对象的基类 NSObject。
- (void)sampleMethod; 演示了如何定义方法。
- 下一行 @end 表示接口结束。
- 下一行演示了如何实现接口 SampleClass。
- SampleMethod 在下一行 (void) sampleMethod 中实现。
- 下一行 @end 表示实现结束。
- 下一行 int main() 是程序的主函数，执行从此处开始。
- 下一行 /*...*/ 将被编译器忽略，已包含以提供额外的程序注释。因此，这些行在程序中称为注释。
- 下一行 NSLog(...) 是一个 Objective-C 函数，会在屏幕上显示消息“Hello, Everyone”。
- 下一行 return 0; 结束 main() 函数并返回数字 0。

## Objective-C 中的基本语法

### Objective-C 标记

标记是 Objective-C 程序中的关键字、标识符、常量、字符串字面量或符号。例如，以下 Objective-C 语句由六个标记组成：

```
NSLog(@"Hello, Everyone \n");
```

各个标记分别如下：

```
NSLog
@
(
 "Hello, Everyone \n"
)
;
```

### 分号：

分号是 Objective-C 程序中的语句终止符。也就是说，每个语句都必须以分号结尾。它表示单个逻辑实体的结束。

例如，考虑以下两个语句：

```
NSLog(@"Hello, Everyone \n");
return 0;
```

### 注释

注释类似于我们 Objective-C 应用程序中的帮助文本，并会被编译器忽略。如下所示，它们以 /* 开头，以 */ 结尾。

```
/* first program in the Objective-C */
```



注释中不能嵌套注释，且它们不能出现在字符串或字符常量中。

## 标识符

Objective-C 标识符用于标识变量、函数或其他用户定义的项目。标识符以字母 A 到 Z、a 到 z 或下划线开头，后跟零个或多个字母、下划线或数字（0 到 9）。

Objective-C 标识符中不允许使用 @、$ 和百分号等标点字符。Objective-C 是一种区分大小写的计算机语言。因此，在 Objective-C 中，Manpower 和 manpower 是两个不同的标识符。以下是一些合适的标识符示例：

```
Kohd lara bac move_name b_213
name50 _temp j b23b9 retVal
```

## 关键字

以下是 Objective-C 中的保留字列表。这些保留字不得用作常量、变量或其他标识符名称。

| auto | else | return | switch |
| :--- | :--- | :--- | :--- |
| break | enum | register | typedef |
| case | extern | long | union |
| const | float | short | unsigned |
| char | goto | signed | void |
| continue | for | sizeof | volatile |
| default | if | struct | while |
| do | int | static | _Packed |
| double | protocol | interface | implementation |
| NSObject | NSInteger | NSNumber | CGFloat |
| property | nonatomic | retain | weak |
| strong | unsafe_unretained | readwrite | readonly |

## Objective-C 中的空白字符

空白行仅包含空白字符，可能带有注释，Objective-C 编译器会完全忽略它。

在 Objective-C 中，空白字符指空格、制表符、换行符和注释。空白字符将语句的一个部分与另一部分分开，并允许编译器确定语句中一个元素（例如 int）在哪里结束，下一个元素从哪里开始。因此，在下面的语句中

```
int ages;
```

为了让编译器能够区分 int 和 ages，两者之间必须至少有一个空白字符（通常是空格）。相比之下，在下面的语句中，

```
fruit = grapes + apples; // get total fruit
```

fruit 和 = 之间，或 = 和 grapes 之间不需要空白字符。但是，为了可读性，我们可以添加任何空白字符。

## Objective-C 中的数据类型

数据类型是 Objective-C 编程语言中用于声明各种变量或函数的综合框架。变量的类型决定其占用的存储空间大小以及记录的位模式如何被解释。Objective-C 类型可分为以下几类：

| 序号 | 类型和描述 |
|---|---|
| 1 | 基本类型 它们是算术类型，分为两类：(a) 整数类型和 (b) 浮点类型。 |
| 2 | 枚举类型 它们再次是算术类型，用于构造在整个程序中只能分配离散整数值的变量。 |
| 3 | void 类型 类型说明符 void 表示没有可访问的值。 |
| 4 | 派生类型 其中包括指针类型、数组类型、结构类型、联合类型和函数类型。 |

聚合类型是数组类型和结构类型的组合。函数的类型表示函数返回值的类型。

## 整数类型

下表包含标准整数类型的信息，包括存储大小和值范围。

| 类型 | 存储大小 | 值范围 |
|---|---|---|
| char | 1 字节 | -128 到 127 或 0 到 255 |
| unsigned char | 1 字节 | 0 到 255 |
| signed char | 1 字节 | -128 到 127 |
| int | 2 或 4 字节 | -32,768 到 32,767 或 -2,147,483,648 到 2,147,483,647 |
| unsigned int | 2 或 4 字节 | 0 到 65,535 或 0 到 4,294,967,295 |
| short | 2 字节 | -32,768 到 32,767 |
| unsigned short | 2 字节 | 0 到 65,535 |
| long | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| unsigned long | 4 字节 | 0 到 4,294,967,295 |

sizeof 运算符可以确定特定平台上类型或变量的精确大小。sizeof(type) 返回对象或类型的存储大小（以字节为单位）。以下是在任何计算机上确定 int 类型大小的示例。

```
#import <Foundation/Foundation.h>

int main() {
    NSLog(@"The Storage size for int : %d \n", sizeof(int));
    return 0;
}
```

## 浮点类型

下表包含典型浮点类型的信息，包括存储大小、值范围和精度。

| 类型 | 存储大小 | 值范围 | 精度 |
|---|---|---|---|
| float | 4 字节 | 1.2E-38 到 3.4E+38 | 6 位小数 |
| double | 8 字节 | 2.3E-308 到 1.7E+308 | 15 位小数 |
| long double | 10 字节 | 3.4E-4932 到 1.1E+4932 | 19 位小数 |

float.h 头文件包含宏，允许我们在应用程序中使用这些值以及有关实数二进制表示的其他信息。以下示例将输出 float 类型占用的存储空间及其范围值。

```
#import <Foundation/Foundation.h>
int main() {
    NSLog(@"The Storage size for float : %d \n",
    sizeof(float));
    return 0;
}
```

## void 类型

void 类型表示没有可用的值。它在三种不同的上下文中使用。

| 序号 | 类型和描述 |
|---|---|
| 1 | 函数返回为 void 多个 Objective-C 函数不返回值或返回 void。没有返回值的函数的返回类型为 void。例如，void exit(int status)。 |
| 2 | 函数参数为 void 有些 Objective-C 函数不接受任何参数。没有参数的函数可以接受 void。例如，int rand(void)。 |

## Objective-C 中的变量

变量只是分配给程序可访问的存储位置的名称。在 Objective-C 中，每个变量都有一个类型，该类型控制变量内存的大小和布局、该内存中存储的值的范围以及可应用于变量的操作集。

变量名可以是字母、数字和下划线字符。请以字母或下划线开头。由于 Objective-C 区分大小写，大写和小写字母不同。

| 序号 | 类型和描述 |
|---|---|
| 1 | char 通常为一个八位字节（一个字节）。它是一种整数类型。 |
| 2 | int 机器最自然的整数大小。 |
| 3 | float 单精度浮点值。 |
| 4 | double 双精度浮点值。 |
| 5 | void 表示无类型。 |

Objective-C 编程语言还定义了不同种类的变量，我们将在后续章节中讨论，例如枚举、指针、数组、结构、联合等。本节将介绍基本变量类型。

## Objective-C 变量定义

在 Objective-C 中，变量定义告诉编译器为变量在哪里以及生成多少存储空间。变量描述描述一种数据类型，并包含该类型的一个或多个变量列表，如下所示。

```
type variablelist;
```

在这种情况下，类型必须是有效的 Objective-C 数据类型，例如 char、wchar_t、int、float、double、bool 或任何用户定义的对象。变量列表可以有一个或多个由逗号分隔的标识符名称。以下是一些有效声明的示例。

```
int   c, d, e;
char  k, kh;
float g, salary;
double q;
```

行 int c, d, e; 声明并定义变量 c、d 和 e，并告诉编译器创建名为 c、d 和 e 的 int 类型变量。

在声明中，可以对变量进行初始化（赋予初始值）。初始化器由等号后跟常量表达式组成，如下所示。

```
type variablename = value;
```

### 示例

```
extern int c = 3, d = 5;    // declaration of c and d.
int c = 3, d = 5;           // definition and initializing c and d.
byte k = 22;                // definition and initializes k.
char y = 'y';               // the variable y has the value 'y'.
```





对于未声明初始化器的变量，具有静态存储持续时间的变量会自动初始化为 NULL（所有字节的值均为 0）。相比之下，所有其他变量的初始值是不确定的。

## Objective-C 变量声明

变量声明向编译器保证存在至少一个具有指定类型和名称的变量，从而允许编译器在无需更多信息的情况下继续进行后续编译。变量声明仅在编译时具有意义；编译器在链接程序时需要实际的变量声明。

在使用多个文件时，变量声明至关重要。你在程序链接时可访问的文件之一中指定变量。要在任何位置定义变量，将使用 extern 关键字。Objective-C 程序中变量可以声明多次，但每个文件、函数或代码块中只能定义一次。

示例：尝试以下示例，其中变量在顶部声明，但在 main 函数内定义和初始化。

```
#import <Foundation/Foundation.h>

// Variable-declaration:
extern int x, y;
extern int z;
extern float f;

int main () {
/* variable definition: */
int x, y;
int z;
float f;

/* actual-initialization */
x = 10;
y = 20;

z = x + y;
NSLog(@"The value of z : %d \n", z);

f = 70.0/3.0;
NSLog(@"The value of f : %f \n", f);

return 0;
}
```

同样的理念也适用于函数声明，即在声明时提供函数名称，而其实际定义随后给出。以下示例使用 C 函数，如我们所知，Objective-C 也支持 C 风格函数。

```
// function-declaration
// func();

int main() {
  // function-call
  int k = func();
}

// function-definition
int func() {
  return 0;
}
```

## Objective-C 左值和右值

在 Objective-C 中，有两种类型的表达式。

- 左值：引用内存位置的表达式称为“左值”表达式。左值可以出现在赋值运算符的左侧或右侧。
- 右值：右值一词指存储在内存某个地址的数据值。右值是不能被赋值的表达式；因此，它可以出现在赋值运算符的右侧，但不能出现在左侧。

变量是左值，因此可以出现在赋值运算符的左侧。由于数值字面量是右值，它们不能被分配，也不能出现在左侧。以下是正确的语句：

```
int k = 20;
```

然而，以下不是合法的语句，会导致编译时错误。

## Objective-C 中的常量

常量表示程序在执行期间无法修改的值。这些值也称为字面量。

任何基本数据类型都可以包括整数常量、浮点常量、字符常量和字符串字面量。此外，还有枚举常量。

常量的处理方式与普通变量相同，只是一旦定义，其值就不会被更改。

## 整数字面量

整数字面量可以是十进制、八进制或十六进制常量。基数或进制由前缀指定：0x 或 0X 表示十六进制，0 表示八进制，无前缀表示十进制。

整数字面量还可以包含由 U 和 L 组成的后缀，分别表示无符号和长整型。后缀可以使用大写或小写字母，顺序任意。

以下是整数字面量的示例：

```
414       /* Legal */
235u      /* Legal */
0xFeeL    /* Legal */
068       /* Illegal: 8 is not octal digit */
032UU     /* Illegal: cannot repeat suffix */
```

其他类型的整数字面量如下所示。

```
95        /* decimal */
0215      /* octal */
0x4b      /* hexadecimal */
30        /* int */
30u       /* unsigned int */
30l       /* long */
50ul      /* unsigned long */
```

## 浮点字面量

浮点字面量由整数部分、小数点、小数部分和指数部分组成。浮点字面量可以用十进制或指数形式表示。

以十进制形式表示时，包括小数点、指数或两者；以指数形式表示时，包括整数部分、小数部分或两者。e 或 E 引入带符号的指数。

以下是浮点字面量的一些示例：

```
3.14159      /* Legal */
314159E-5L   /* Legal */
510E         /* Illegal: the incomplete exponent */
210f         /* Illegal: no decimal or exponent */
.e55         /* Illegal: missing integer or the
              fraction */
```

## 字符常量

字符字面量（例如 'x'）包含在单引号中，可以存储在简单的 char 变量中。

Objective-C 中的字符字面量可以是简单字符（例如 'x'）、转义序列（例如 '\t'）或通用字符（例如 '\u02C0'）。

在 C 中，某些字母后跟反斜杠具有特殊含义，表示换行符 (\n) 或制表符 (\t) 等内容。这些转义序列代码的列表如下。

| 转义序列 | 含义 |
|---|---|
| \\ | \ 字符 |
| \' | ' 字符 |
| \" | " 字符 |
| \? | ? 字符 |
| \a | 警报或铃声 |
| \b | 退格 |
| \f | 换页 |
| \n | 换行 |
| \r | 回车 |
| \t | 水平制表符 |
| \v | 垂直制表符 |
| \ooo | 一到三位数的八进制数 |
| \xhh... | 一位或多位数的十六进制数 |

以下是几个转义序列字符的示例。

```
#import <Foundation/Foundation.h>

int main() {
    NSLog(@"Hello\tEveryone\n\n");
    return 0;
}
```

## 字符串字面量

双引号“”用于包围字符串字面量或常量。字符串中的字符与字符字面量类似，可以是普通字符、转义序列和通用字符。我们可以使用字符串字面量和空白字符将长行分成多行。

以下是一些字符串字面量示例。所有三种变体中的字符串都相同。

```
"hello, sweetie"
"hello, \
sweetie"
"hello, " "s" "sweetie"
```

## 常量定义

在 C 中，定义常量有两种简单的方法。

- 使用 #define 预处理器
- 使用 const 关键字

### #define 预处理器

以下是使用 #define 预处理器声明常量的语法：

```
#define identifier value
```

### 示例：

```
#import <Foundation/Foundation.h>
#define LENGTH 10
#define WIDTH 5
#define NEWLINE '\n'
int main() {
   int area;
   area = LENGTH * WIDTH;
   NSLog(@"The value of area : %d", area);
   NSLog(@"%c", NEWLINE);
   return 0;
}
```

### const 关键字

可以使用 const 前缀声明特定类型的常量，如下所示。

```
const type variable = value;
```

### 示例：

```
#import <Foundation/Foundation.h>
int main() {
   const int LENGTH = 20;
   const int WIDTH = 15;
   const char NEWLINE = '\n';
   int area;
   area = LENGTH * WIDTH;
   NSLog(@"The value of area : %d", area);
   NSLog(@"%c", NEWLINE);
   return 0;
}
```

## Objective-C 中的运算符

Objective-C 中的运算符是指示编译器执行特定数学或逻辑操作的符号。Objective-C 语言有多种内置运算符，包括以下内容：

- 算术运算符
- 赋值运算符
- 关系运算符
- 位运算符
- 逻辑运算符
- 杂项运算符

本节将介绍算术、关系、逻辑、位、赋值及其他运算符。

### Objective-C 中的算术运算符

下表列出了 Objective-C 编程语言提供的所有算术运算符。假设变量 A 的值为 20，变量 B 的值为 30，则。

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| + | 将两个操作数相加 | C + D 将给出 30 |
| - | 用第一个操作数减去第二个操作数 | C - D 将给出 -12 |
| * | 将两个操作数相乘 | C * D 将给出 100 |
| / | 将分子除以分母 | C / D 将给出 3 |
| % | 取模运算符，即整数除法后的余数 | D % C 将给出 0 |
| ++ | 自增运算符将整数值加一 | C++ 将给出 14 |
| -- | 自减运算符将整数值减一 | C-- 将给出 7 |

### 关系运算符

下表列出了 Objective-C 编程语言提供的所有关系运算符。假设变量 C 的值为 20，变量 D 的值为 30，则。

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| == | 比较两个操作数的值；如果相等，则条件为真。 | (C == D) 不为真。 |
| != | 比较两个操作数的值；如果不相等，则条件为真。 | (C != D) 为真。 |
| > | 如果左操作数的值大于右操作数的值，则条件为真。 | (C > D) 不为真。 |
| < | 如果左操作数的值小于右操作数的值，则条件为真。 | (C < D) 为真。 |
| >= | 如果左操作数的值大于或等于右操作数的值，则条件为真。 | (C >= D) 不为真。 |
| <= | 如果左操作数的值小于或等于右操作数的值，则条件为真。 | (C <= D) 为真。 |





## Objective-C 中的逻辑运算符

下表列出了 Objective-C 编程语言提供的所有逻辑运算符。假设变量 C 为 1，变量 D 为 0，则。

| Operator | Description | Example |
| :--- | :--- | :--- |
| && | 定义为逻辑 AND 运算符。如果两个操作数都非零，则条件满足。 | (C && D) 为假。 |
| \|\| | 定义为逻辑 OR 运算符。如果两个操作数中有任何一个非零，则条件满足。 | (C \|\| D) 为真。 |
| ! | 定义为逻辑 NOT 运算符。在 Objective-C 中，用于反转其操作数的逻辑状态。当条件为真时，逻辑 NOT 运算符返回假。 | !(C && D) 为真。 |

## 位运算符

位运算符对位进行操作并逐位执行运算。&、| 和 ^ 的真值表如下所示。

| c | d | c & d | c ^ d |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |

假设 C = 70；D = 23；现在，以二进制格式表示，它们如下所示：

```
C = 0011 1100
D = 0000 1011
----------------
C&D = 0000 1100
C|D = 0011 1101
C^D = 0011 0001
~C = 1100 0011
```

Objective-C 提供的位运算如下表所示。假设变量 C 的值为 70，变量 D 的值为 23，则。

| Operator | Description | Example |
| :--- | :--- | :--- |
| & | 二进制 AND 运算符：如果某位同时存在于两个操作数中，则将其复制到结果中。 | (C & D) 将得到 12，即 0000 1100 |
| \| | 二进制 OR 运算符：如果某位存在于两个操作数中，则将其复制。 | (C \| D) 将得到 61，即 0011 1101 |
| ^ | 如果某位在一个操作数中设置但不在两个中都设置，则二进制 XOR 运算符将其复制。 | (C ^ D) 将得到 49，即 0011 0001 |
| ~ | 二进制补码运算符是一个一元运算符，用于“翻转”位。 | (~C) 将得到 -61，在二的补码形式中为 1100 0011。 |
| << | 左移二进制运算符：左操作数的值将向左移动右操作数给定的位数。 | C << 2 将得到 240，即 1111 0000 |
| >> | 右移二进制运算符：左操作数的值将向右移动右操作数给定的位数。 | C >> 2 将得到 15，即 0000 1111 |

## 赋值运算符

Objective-C 语言支持以下赋值运算符：

| Operator | Description | Example |
| :--- | :--- | :--- |
| = | 简单赋值运算符将右操作数的值赋给左操作数。 | Z = X + Y 将把 X + Y 的值赋给 Z |
| += | 它将右操作数加到左操作数上，并将结果值赋给左操作数。 | Z += X 等同于 Z = Z + X |
| -= | 它用左操作数减去右操作数，并将结果值赋给左操作数。 | Z -= X 等同于 Z = Z - X |
| *= | 乘法赋值运算符。该操作将右操作数乘以左操作数，并将乘积赋给左操作数。 | Z *= X 等同于 Z = Z * X |
| /= | 除法赋值运算符：用左操作数除以右操作数，并将结果值赋给左操作数。 | Z /= X 等同于 Z = Z / X |
| %= | 取模赋值运算符。它使用两个操作数计算取模，并将结果赋给左操作数。 | Z %= X 等同于 Z = Z % X |

| <<= | 赋值左移运算符。 | Z <<= 2 与 Z = Z << 2 相同 |
| >>= | 赋值右移运算符。 | Z >>= 2 与 Z = Z >> 2 相同 |
| &= | 按位与赋值运算符。 | Z &= 2 与 Z = Z & 2 相同 |
| ^= | 按位异或赋值运算符。 | Z ^= 2 与 Z = Z ^ 2 相同 |
| |= | 按位或赋值运算符。 | Z |= 2 与 Z = Z \| 2 相同 |

## 其他运算符：sizeof 与三元运算符

Objective-C 语言提供的其他基本运算包括 sizeof 和 ?:

| Operator | Description | Example |
|---|---|---|
| sizeof() | 返回变量的大小。 | sizeof(x)，其中 x 是整数，将返回 4。 |
| & | 返回变量的地址。 | &x 将给出变量的实际地址。 |
| * | 指向变量的指针。 | *x; 将指向一个变量。 |
| ?: | 条件表达式 | 如果条件为真 ? 则值 A : 否则值 B。 |

## Objective-C 中的运算符优先级

运算符优先级控制表达式中单词的分组方式。这会影响表达式的求值。

某些运算符的优先级高于其他运算符；例如，乘法运算符的优先级高于加法运算符。例如，c = 17 + 3 * 4；在这里，c 被赋值为 29，而不是 80，因为运算符 * 的优先级高于 +，因此它先与 3*4 相乘，然后再加到 12。

在这里，优先级最高的运算符位于表格顶部，而优先级最低的运算符位于底部。在表达式中，优先级较高的运算符将首先被求值。

| 类别 | 运算符 | 结合方向 |
|---|---|---|
| 后缀 | () [] -> . ++ -- | 从左到右 |
| 一元 | + - ! ~ ++ -- (type)* sizeof | 从右到左 |
| 乘法 | * / % | 从左到右 |
| 加法 | + - | 从左到右 |
| 移位 | << >> | 从左到右 |
| 关系 | < <= > >= | 从左到右 |
| 相等 | == != | 从左到右 |
| 按位异或 | ^ | 从左到右 |
| 按位或 | \| | 从左到右 |
| 逻辑与 | && | 从左到右 |
| 逻辑或 | \|\| | 从左到右 |
| 条件 | ?: | 从右到左 |
| 赋值 | = += -= *= /= %= >>= <<= &= ^= \|= | 从右到左 |
| 逗号 | , | 从左到右 |

## Objective-C 中的循环

有时我们需要多次执行一个代码块。通常，语句按以下顺序执行：函数中的第一条语句先执行，然后是第二条，以此类推。编程语言中的控制结构允许更复杂的执行路径。循环语句允许我们多次运行一条语句或一组语句。Objective-C 编程语言包含以下循环类型以满足循环需求。

![](img/71198cb7d44aaff73322e67f971b537e_47_0.png)

Objective-C 中的循环。

| 序号 | 循环类型和描述 |
| :--- | :--- |
| 1 | while 循环<br>当特定条件为真时，重复执行一条语句或一组语句。<br>在运行循环体之前，它会检查条件。 |
| 2 | for 循环<br>当一系列语句多次执行时，维护循环变量的代码会被简化。 |
| 3 | do...while 循环<br>它类似于 while 语句。区别在于它在循环体之后检查条件。 |
| 4 | 嵌套循环<br>while、for 或 do while 循环可以包含一个或多个循环。 |

## 循环控制语句

循环控制语句会改变执行顺序。当执行退出该作用域时，在该作用域中生成的所有自动对象都会被删除。

Objective-C 支持以下控制语句。要了解有关控制语句的更多信息，请单击下面的链接。

| 序号 | 控制语句和描述 |
| :--- | :--- |
| 1 | break 语句<br>终止循环或 switch 语句，并将执行转移到循环或 switch 之后的紧邻语句。 |
| 2 | continue 语句<br>循环将跳过其余主体，并在重复前立即重新测试其状态。 |

## 无限循环

如果条件永远不会变为假，循环将变成无限循环。传统上，for 循环用于此目的。因为三个 for 循环表达式都不是必需的，我们可以通过留空条件表达式来创建一个无限循环。

```
#import <Foundation/Foundation.h>

int main () {

   for( ; ; ) {
      NSLog(@"loop will run forever.\n");
   }

   return 0;
}




当条件语句缺失时，它被认为为真。尽管我们可以使用初始化和增量表达式，但 Objective-C 程序员更倾向于使用 for(;) 构造来表示无限循环。

## Objective-C 中的决策

程序员必须定义一个或多个条件，由程序进行评估或测试，以及在条件被发现为真时执行的语句或语句组，可选地，在条件被判定为假时运行的进一步语句。

大多数编程语言中常见决策框架的一般形式如下所示。

![](img/71198cb7d44aaff73322e67f971b537e_49_0.png)

Objective-C 中的决策。

Objective-C 编程语言将任何非零且非空值视为真，但任何零或空值视为假。

Objective-C 编程语言包含以下决策语句。

| 序号 | 语句和描述 |
| :--- | :--- |
| 1 | if 语句<br>if 语句中，布尔表达式后跟一个或多个语句。 |
| 2 | if...else 语句<br>当布尔表达式为假时，可选的 else 语句跟在 if 语句之后。 |
| 3 | 嵌套 if 语句<br>一个 if 或 else if 语句可以用在另一个 if 或 else if 语句内部。 |
| 4 | switch 语句<br>switch 语句检查变量与一组值的相等性。 |
| 5 | 嵌套 switch 语句<br>一个 switch 语句可以用在另一个 switch 语句内部。 |

## ?: 运算符

我们讨论了条件运算符?:，它可用于替换 if...else 表达式。它的整体形式如下所示。

```
Exp1? Exp2 : Exp3 ;
```

其中 Exp1、Exp2 和 Exp3 为表达式。请注意冒号的用法和位置。

? 表达式的值按以下方式确定：先对 Exp1 求值。如果为真，则对 Exp2 求值，整个表达式的值由此确定。如果 Exp1 为假，则对 Exp3 求值，其值即为表达式的值。

## Objective-C 中的函数

Objective-C 中的函数是执行特定活动的一组语句。每个 Objective-C 程序都有一个名为 main() 的 C 函数，即使是最简单的应用程序也可能声明额外的函数。

我们可以将代码拆分为各种函数。如何将代码拆分到不同的函数中由我们决定，但在逻辑上，每个函数都应完成特定任务。

函数声明会向编译器告知函数的名称、返回类型和参数。函数体由其定义指定。

在 Objective-C 中，函数被称为方法。

Objective-C 基础框架包含各种应用程序可调用的内置方法。例如，appendString() 函数将一个字符串追加到另一个字符串。

方法有多种名称，包括函数、子程序、进程等。

## 创建方法

以下是 Objective-C 编程语言中方法定义的一般形式：

```
- (returnType) methodName:(argumentType1) argumentName1
joiningArgument2:(argumentType2) argumentName2 ....
joiningArgumentn:(argumentTypeN) argumentNameN {
    body of function
}
```

在 Objective-C 编程语言中，方法规范由方法头和方法体组成。以下是方法的所有组件：

- 返回类型：在 Objective-C 中，方法可以将值作为其 returnType 返回。返回类型指定函数值的数据类型。有些方法执行必要任务但不返回值。在这种情况下，术语 void 用作 returnType。
- 方法名：这是方法的实际名称。方法签名由方法名和参数列表组成。
- 参数：参数类似于占位符。当我们调用函数时，会传递带有值的参数。此值称为实际参数或实参。方法的参数列表指定参数的类型、顺序和数量。参数是可选的；方法可能没有任何参数。
- 连接参数：连接参数在调用时使代码更易读且更明确。
- 方法体：方法体由描述方法执行操作的语句组成。

示例：以下是 max() 方法的源代码。该函数接受两个参数 numb1 和 numb2，并返回两者中较大的一个：

```
/* function returning max between two numbers */
- (int) max:(int) numb1 secondNumber:(int) numb2 {
/* the local variable declaration */
int result;

if (numb1 > numb2) {
    result = numb1;
} else {
    result = numb2;
}

return result;
}
```

## 方法声明

方法声明向编译器提供函数名称和调用方式。Objective-C 方法中函数的实际主体可以独立指定。

Objective-C 中的方法声明包含以下组件：

```
- (returnType) functionName:(argumentType1) argumentName1
joiningArgument2:(argumentType2) argumentName2 ....
joiningArgumentn:(argumentTypeN) argumentNameN;
```

上述描述的函数 max() 的方法声明如下：

```
- (int) max:(int) numb1 andNum2:(int) numb2;
```

当在一个源文件中定义方法并在另一个文件中调用时，方法声明是必需的。在这种情况下，应在调用函数的文件开头声明该函数。

## 调用方法

创建 Objective-C 方法时，我们定义函数必须完成的任务。必须调用该函数以完成指定操作，从而使用该方法。

当程序调用函数时，程序控制权将传递给被调用的方法。被调用的方法执行指定任务，并在遇到 return 语句或函数结束的右大括号时，将程序控制权返回给主程序。

调用方法时，只需提供方法名和所需参数，如果方法返回结果，我们可以将其保存。例如，

```
#import <Foundation/Foundation.h>
@interface SampleClass : NSObject
/* method-declaration */
- (int)max: (int) numb1 andNum2: (int) numb2;
@end

@implementation SampleClass
/* method returning max between two numbers */
- (int)max: (int) numb1 andNum2: (int) numb2 {
    /* the local variable declaration */
    int result;

    if (numb1 > numb2) {
        result = numb1;
    } else {
        result = numb2;
    }

    return result;
}

@end

int main () {
    /* the local variable definition */
    int x = 200;
    int y = 100;
    int ret;

    SampleClass *sampleClass = [[SampleClass alloc] init];

    /* calling method to get the max value */
    ret = [sampleClass max:x andNum2:y];
    NSLog(@"Max value is: %d\n", ret );
    return 0;
}
```

## 函数参数

如果函数接受参数，则必须定义变量以接受参数值。在 Objective-C 中，这些变量称为函数的形式参数。

形式参数的操作方式与函数内的其他局部变量类似，在进入时生成，在离开时删除。

调用函数时，有两种传递参数的方法。

| 序号 | 调用类型和描述 |
| :--- | :--- |
| 1 | 按值调用<br>此方法将参数的实际值复制到函数的形式参数中。在这种情况下，对函数内参数的更改不会影响参数。 |
| 2 | 按引用调用<br>此方法将参数的地址插入到形式参数中。该地址在函数内用于获取调用中使用的实际参数。这意味着对参数的更改会影响参数。 |

传递参数时，Objective-C 默认采用按值调用。通常，这意味着函数内的代码不能更改用于调用函数的参数，使用 max() 函数时也是同样的方式。

## Objective-C 中的块

Objective-C 类是一种将数据与相关功能相结合的对象类型。有时，表达单个任务或动作单元比方法集合更合适。

将块添加到 C、Objective-C 和 C++ 中，使得可以创建可像值一样传递给方法和函数的独立代码块。可以将块添加到 NSArray 或 NSDictionary 等集合中，因为它们是 Objective-C 对象。它们可与其他编程语言中的闭包或 Lambda 表达式相比较，因为它们也可以捕获周围作用域中的值。





## Simple Block Declaration Syntax

```
returntype (^block_Name)(argument_Type);
```

## Implementation of a Simple Block

```
returntype (^block_Name)(argument_Type) = ^ {
};
```

Here's an easy example:

```
void (^simpleBlock)(void) = ^{
    NSLog(@"This is block");
};
```

## Blocks take arguments and return values

Blocks, like methods and functions, can take arguments and return values.

Here's a simple example of creating and running a block with parameters and return values.

```
double (^multiplyTwoValues)(double, double) =
    ^(double firstValue, double secondValue) {
        return firstValue * secondValue;
    };

double result = multiplyTwoValues(12, 41);
NSLog(@"Result is %f", result);
```

## Blocks using the type definitions

Here's an easy example of using typedef in a block. Please remember that this sample does not yet operate with the online compiler. To execute the same, use Xcode.

```
#import <Foundation/Foundation.h>

typedef void (^CompletionBlock)();
@interface SampleClass:NSObject
- (void)performActionWithCompletion:(CompletionBlock)completionBlock;
@end
```

```
@implementation SampleClass
- (void)performActionWithCompletion:(CompletionBlock)completionBlock {
    NSLog(@"ActionPerformed");
    completionBlock();
}
@end
```

```
int main() {
    /* my first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass performActionWithCompletion:^{
        NSLog(@"The Completion is called to intimate action is performed");
    }];
    return 0;
}
```

## Numbers in Objective-C

To preserve fundamental data types such as int, float, and bool in object form in the Objective-C programming language.

The following table lists the most significant Objective-C methods for dealing with NSNumber.

| Sr. No. | Method and Description |
|---|---|
| 1 | + (NSNumber *)numberWithBool:(BOOL)value 使用提供的值作为BOOL创建并返回NSNumber对象。 |
| 2 | + (NSNumber *)numberWithChar:(char)value 使用指定的值作为有符号char创建并返回NSNumber对象。 |
| 3 | + (NSNumber *)numberWithDouble:(double)value 使用指定的值作为double创建并返回NSNumber对象。 |
| 4 | + (NSNumber *)numberWithFloat:(float)value 使用指定的值作为float创建并返回NSNumber对象。 |
| 5 | + (NSNumber *)numberWithInt:(int)value<br>使用指定的值作为有符号int创建并返回NSNumber对象。 |
| 6 | + (NSNumber *)numberWithInteger:(NSInteger)value<br>使用提供的值（视为NSInteger）创建并返回NSNumber对象。 |
| 7 | – (BOOL)boolValue<br>以BOOL形式返回接收者的值。 |
| 8 | – (char)charValue<br>以char形式返回接收者的值。 |
| 9 | – (double)doubleValue<br>以double形式返回接收者的值。 |
| 10 | – (float)floatValue<br>以float形式返回接收者的值。 |
| 11 | – (NSInteger)integerValue<br>以NSInteger形式返回接收者的值。 |
| 12 | – (int)intValue<br>以int形式返回接收者的值。 |
| 13 | – (NSString *)stringValue<br>以人类可读字符串形式返回接收者的值。 |

Here's a basic example of using NSNumber to multiply two numbers and return the result.

```
#import <Foundation/Foundation.h>

@interface SampleClass:NSObject
- (NSNumber *)multiplyA:(NSNumber *)a withB:(NSNumber *)b;
@end
```

```
@implementation SampleClass
- (NSNumber *)multiplyA:(NSNumber *)a withB:(NSNumber *)b {
    float number1 = [a floatValue];
    float number2 = [b floatValue];
    float product = number1 * number2;
    NSNumber *result = [NSNumber numberWithFloat:product];
    return result;
}
@end
```

```
int main() {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    SampleClass *sampleClass = [[SampleClass alloc] init];
    NSNumber *a = [NSNumber numberWithFloat:10.5];
    NSNumber *b = [NSNumber numberWithFloat:10.0];
    NSNumber *result = [SampleClass multiplyA:a withB:b];
    NSString *resultString = [result stringValue];
    NSLog(@"Product is %@", resultString);
    [pool drain];
    return 0;
}
```

## Arrays in Objective-C

The array data structure in the Objective-C programming language may hold a fixed-size sequential collection of the elements of the same type. A collection of data is stored in an array, although it is generally more convenient to conceive an array as a collection of variables of the same type.

Instead of defining individual variables like number0, number1,..., and number99, we define one array variable like numbers and use numbers[0], numbers[1],..., and numbers[99] to represent individual variables. An index is used to access a specific element in an array.

All arrays are made up of contiguous memory locations. The first element refers to the lowest address, while the last element corresponds to the highest address.

| 第一个元素 | | | | 最后一个元素 |
|---|---|---|---|---|
| Number[0] | Number[1] | Number[2] | Number[3] | ...... |

Array in Objective-C.

## Declaring Arrays

In Objective-C, a programmer defines an array by describing the kind of elements and the quantity of elements needed by the array as follows:

```
type array_Name [ array_Size ];
```

This is referred to as a single-dimensional array. The arraySize constant must be bigger than zero, and the type can be any acceptable Objective-C data type. For example, to declare a 10-element array of type double named balance, use the following statement:

```
double balance[20];
```

Balance is now a variable array that can store up to ten double numbers.

## Arrays Initialization

In Objective-C, we may initialize an array one by one or with a single line, as seen below.

```
double balance[5] = {2000.0, 3.0, 4.4, 19.0, 56.0};
```

The number of values between the braces { } cannot exceed the number of items declared for the array between the square brackets [ ]. The following is an example of assigning a single array element.

If the array size is not specified, an array only large enough to accommodate the initialization is generated. As a result, if we write:

```
double balance[] = {2000.0, 3.0, 4.4, 19.0, 56.0};
```

We will construct the same array as in the previous example.

```
balance[4] = 56.0;
```

The preceding statement assigns a value of 56.0 to the array's fifth member. Because all arrays have 0 as the index of their first element, also known as the base index, the array with the fourth index will be the fifth, that is, the last element.

## Accessing Array Elements

The array name is indexed to find an element. This is accomplished by following the array name with the element's index enclosed in square brackets. As an example,

```
double salary = balance[8];
```

The above code will choose the 9th member from the array and assign its value to the salary variable. The following is an example that employs all three concepts mentioned earlier: declaration, assignment, and array access.

```
#import <Foundation/Foundation.h>

int main() {
    int nm[10]; /* nm is an array of 10 integers */
    int x, y;

    /* initialize elements of array nm to 0 */
    for (x = 0; x < 10; x++) {
        nm[x] = x + 100; /* set element at location x to x + 100 */
    }

    /* output each array element's value */
    for (y = 0; y < 10; y++) {
        NSLog(@"The Element[%d] = %d\n", y, nm[y]);
    }

    return 0;
}
```

## Arrays in Objective-C in Depth

Arrays are vital in Objective-C and require a lot more information. The following are a few key array ideas that any Objective-C developer should understand:

| Sr. No. | Concept and Description |
| :--- | :--- |
| 1 | 多维数组 Objective-C支持多维数组。二维数组是最基本的多维数组类型。 |
| 2 | 将数组传递给函数 我们可以通过提供不带索引的数组名，将数组指针传递给方法。 |
| 3 | 从函数返回数组 Objective-C中的函数可以返回数组。 |
| 4 | 数组指针 通过仅指定不带任何索引的数组名，我们可以生成对数组第一个元素的引用。 |





## Objective-C 中的指针

Objective-C 指针简单且易于学习。使用指针可以更轻松地完成某些 Objective-C 编程任务，而另一些任务（例如动态内存分配）则离不开指针。因此，学习指针是成为熟练的 Objective-C 程序员所必需的。让我们从小步骤开始逐步学习。

如你所知，每个变量都是一个内存位置。在 Objective-C 中，每个内存位置都有一个地址，可以使用取地址运算符（&）来访问，该运算符表示内存地址。请参考以下示例，它打印指定变量的地址。

```
#import <Foundation/Foundation.h>

int main () {
   int var1;
   char var2[10];

   NSLog(@"The Address of var1 variable is: %x\n",
   &var1 );

   NSLog(@"The Address of var2 variable is: %x\n",
   &var2 );

   return 0;
}
```

## Objective-C 中的指针究竟是什么？

在 Objective-C 中，指针是一个变量，其值是另一个变量的地址，即内存位置的直接地址。与任何变量或常量一样，指针在用于存储任何变量地址之前必须先声明。指针变量声明的一般形式如下：

```
type *var_name;
```

在 Objective-C 中，指针的基类型是 type，它必须是有效的 Objective-C 数据类型，指针变量的名称是 var_name。Objective-C 中用于声明指针的星号 * 与用于乘法的星号相同。不过，在这里，星号表示该变量为指针。有效的指针声明如下：

```
int     *ip;    /* pointer to integer */
double  *dp;    /* pointer to double */
float   *fp;    /* pointer to float */
char    *ch;    /* pointer to character */
```

所有指针值（无论是整数、浮点数、字符还是其他类型）的真实数据类型都是表示内存位置的长十六进制数。不同数据类型指针之间唯一的区别在于指针所指向的变量或常量的数据类型。

## 指针如何工作？

使用指针时，我们经常执行的重要操作只有少数几个。(a) 创建指针变量，(b) 将变量的地址赋值给指针，(c) 最终通过指针变量访问地址处的值。这是使用一元运算符 * 完成的，该运算符返回其参数所给位置的变量值。以下示例使用了这些操作：

```
#import <Foundation/Foundation.h>

int main () {
    int   var = 30;   /* actual variable-declaration */
    int   *ip;        /* pointer variable-declaration */

    ip  = &var;       /* store address of var in the pointer variable*/

    NSLog(@"Address of var variable: %x\n", &var  );

    /* address stored in the pointer variable */
    NSLog(@"Address stored in the ip variable: %x\n", ip );

    /* access value using the pointer */
    NSLog(@"The Value of *ip variable: %d\n", *ip );

    return 0;
}
```

## Objective-C 空指针

在 Objective-C 中，如果未知分配的地址，通常最好将 NULL 值赋给指针变量。这在变量声明期间完成。空指针是在 Objective-C 中被赋予 NULL 值的指针。

Objective-C 中的 NULL 指针是多个标准库中声明的零值常量。请查看以下程序：

```
#import <Foundation/Foundation.h>

int main () {
   int  *ptr = NULL;
   NSLog(@"Value of the ptr is : %x\n", ptr );
   return 0;
}
```

在 Objective-C 中编译和执行给定代码时，会产生以下结果：

Value of ptr is: 0

大多数操作系统禁止应用程序访问地址 0 处的内存，因为操作系统保留了该内存。但是，内存地址 0 很重要，因为它指示指针不应指向可访问的内存区域。同样，如果指针具有 null（零）值，则假定它指向空。

要检查空指针，请使用以下语句：

if(ptr)    /* 如果 x 不为 null 则成功 */
if(!ptr)   /* 如果 x 为 null 则成功 */

## 关于 Objective-C 指针的详细信息

指针在 Objective-C 编程中至关重要，包含几个简单的概念。以下是每位 Objective-C 开发者都应了解的几个关键指针概念：

| 序号 | 概念和描述 |
|---|---|
| 1 | Objective-C - 指针运算<br>指针上可用四个算术运算符：++、--、+、- |
| 2 | Objective-C - 指针数组<br>数组可用于包含指针集合。 |
| 3 | Objective-C - 指针的指针<br>Objective-C 支持指针的指针，以此类推。 |
| 4 | 在 Objective-C 中将指针传递给函数<br>通过引用或地址传递参数允许被调用的函数<br>更改调用代码中提供的参数。 |
| 5 | 在 Objective-C 中从函数返回指针<br>Objective-C 中的函数可以返回指向局部变量、静态变量或动态分配内存的指针。 |

## Objective-C 中的字符串

在 Objective-C 编程语言中，字符串由 NSString 表示，其子类 NSMutableString 提供了用于构建字符串对象的众多方法。Objective-C @"..." 语法是生成字符串对象的最简单方法。

```
NSString *greeting = @"Heyyy";
```

以下是生成和打印字符串的简单示例。

```
#import <Foundation/Foundation.h>

int main () {
   NSString *greeting = @"Heyyy";

   NSLog(@"The Greeting message is: %@\n", greeting );

   return 0;
}
```

Objective-C 提供了大量操作字符串的技术。

| 序号 | 方法和用途 |
|---|---|
| 1 | – (NSString *)capitalizedString;<br>返回接收者的大写形式。 |
| 2 | – (unichar)characterAtIndex:(NSUInteger)index;<br>返回给定数组位置的字符。 |
| 3 | – (double)doubleValue;<br>作为 double，此方法返回接收者文本的浮点值。 |
| 4 | – (float)floatValue;<br>作为 float，它返回接收者文本的浮点值。 |
| 5 | – (BOOL)hasPrefix:(NSString *)aString;<br>布尔值指示提供的字符串是否匹配接收者的起始字符。 |
| 6 | – (BOOL)hasSuffix:(NSString *)aString;<br>布尔值指示提供的字符串是否匹配接收者的结束字符。 |
| 7 | – (id)initWithFormat:(NSString *)format ...;<br>返回通过将给定格式字符串作为模板进行格式化，然后替换其余参数值而创建的 NSString 对象。 |
| 8 | – (NSInteger)integerValue;<br>返回接收者文本的 NSInteger 值。 |
| 9 | – (BOOL)isEqualToString:(NSString *)aString;<br>返回布尔值，指示提供的字符串和接收者是否使用基于 Unicode 的字面比较相等。 |
| 10 | – (NSUInteger)length;<br>返回接收者中的 Unicode 字符数。 |
| 11 | – (NSString *)lowercaseString;<br>返回接收者的小写形式。 |
| 12 | – (NSRange)rangeOfString:(NSString *)aString;<br>返回指定字符串在接收者中首次出现的范围。 |
| 13 | – (NSString *)stringByAppendingFormat:(NSString *)format ...;<br>返回通过将由提供的格式字符串和以下参数组成的字符串附加到接收者而创建的字符串。 |
| 14 | – (NSString *)stringByTrimmingCharactersInSet:(NSCharacterSet *)set;<br>返回通过从接收者特定字符集的两端消除字符而创建的新字符串。 |
| 15 | – (NSString *)substringFromIndex:(NSUInteger)anIndex;<br>返回包含接收者从提供的索引到末尾的字符的新字符串。 |

以下示例使用了上述讨论的几个函数：

```
#import <Foundation/Foundation.h>

int main ()
{
    NSString *str1 = @"Hello";
    NSString *str2 = @"Everyone";
    NSString *str3;
    int len ;
}
```





```objective-c
NSAutoreleasePool * pool = [ [NSAutoreleasePool
alloc] init];

/* uppercase-string */
str3 = [str2 uppercaseString];
NSLog(@"Uppercase-String : %@\n", str3 );

/* concatenates the str1 and str2 */
str3 = [str1 stringByAppendingFormat:@"Everyone"];
NSLog(@"Concatenated-string: %@\n", str3 );

/* total length of the str3 after concatenation */
len = [str3 length];
NSLog(@"Length of the Str3 : %d\n", len );

/* InitWithFormat */
str3 = [[NSString alloc] initWithFormat:@"%@ %@", str1, str2];
NSLog(@"Using initWithFormat: %@\n", str3 );
[pool drain];

return 0;
}
```

## Objective-C 中的结构体

Objective-C 中的数组使我们能够构造可存储多个同类型数据项的变量类型。不过，结构体是 Objective-C 编程中另一种用户定义的数据类型，允许我们混合各种类型的数据项。

结构体用于表示数据。假设我们想跟踪你的图书馆书籍。我们可能希望记录每本书的以下特性：

- 标题
- 作者
- 主题
- 书籍 ID

## 创建结构体

定义结构体需要使用 struct 语句。struct 语句为我们的代码创建一个带有多个成员的新数据类型。struct 语句的格式如下所示。

```objective-c
struct [structure tag] {
    member-definition;
    member-definition;
    ...
    Member-definition;
} [one or more structure variables];
```

在 Objective-C 中，结构体标签是可选的，每个成员定义都是标准变量定义，例如 int i; float f; 或任何其他可接受的变量定义。虽然这是可选的，但我们可以在结构体定义之后、最终分号之前声明一个或多个结构体变量。这就是我们声明 Book 结构体的方式。

```objective-c
struct Books {
    NSString *title;
    NSString *authors;
    NSString *subjects;
    int bookid;
} book;
```

## 访问结构体成员

成员访问运算符用于访问任何结构体成员。Objective-C 中的成员访问运算符由结构体变量名与要访问的结构体成员名之间的句点表示。要定义结构体类型的变量，我们将使用 struct 关键字。下面的示例演示了如何使用结构体。

```objective-c
#import <Foundation/Foundation.h>

struct Books {
    NSString *title;
    NSString *authors;
    NSString *subjects;
    int bookid;
};
```

```objective-c
int main() {
    struct Books Book1; /* Declare Book1 of the type Book */
    struct Books Book2; /* Declare Book2 of the type Book */

    /* book1 specification */
    Book1.title = @"Objective-C Programming";
    Book1.author = @"Luka Mli";
    Book1.subject = @" Tutorial of Objective-C Programming";
    Book1.bookid = 4387307;

    /* book2 specification */
    Book2.title = @"Telecom Billing";
    Book2.author = @"Sara Ali";
    Book2.subjects = @" Tutorial of Telecom Billing";
    Book2.bookid = 9875701;

    /* print Book1 info */
    NSLog(@"Book 1 title : %@\n", Book1.title);
    NSLog(@"Book 1 authors : %@\n", Book1.author);
    NSLog(@"Book 1 subjects : %@\n", Book1.subjects);
    NSLog(@"Book 1 bookid : %d\n", Book1.bookid);

    /* print Book2 info */
    NSLog(@"Book 2 title : %@\n", Book2.title);
    NSLog(@"Book 2 authors : %@\n", Book2.author);
    NSLog(@"Book 2 subjects : %@\n", Book2.subjects);
    NSLog(@"Book 2 bookid : %d\n", Book2.bookid);

    return 0;
}
```

## 作为函数参数的结构体

结构体可以像任何其他变量或指针一样作为函数参数传递。我们将以与前面示例相同的方式访问结构体变量。

```objective-c
#import <Foundation/Foundation.h>

struct Books {
    NSString *title;
    NSString *authors;
    NSString *subjects;
    int bookid;
};

@interface SampleClass:NSObject
/* function-declaration */
- (void) printBook:( struct Books) book ;
@end

@implementation SampleClass
- (void) printBook:( struct Books) book {
    NSLog(@"Book title : %@\n", book.title);
    NSLog(@"Book authors : %@\n", book.authors);
    NSLog(@"Book subjects : %@\n", book.subjects);
    NSLog(@"Book bookid : %d\n", book.bookid);
}
@end

int main() {
    struct Books Book1; /* Declare Book1 of the type Book */
    struct Books Book2; /* Declare Book2 of the type Book */

    /* book1 specification */
    Book1.title = @"Objective-C Programming";
    Book1.authors = @"Luka Mli";
    Book1.subjects = @" Tutorial of Objective-C Programming";
    Book1.bookid = 4387307;

    /* book2 specification */
    Book2.title = @"Telecom Billing";
    Book2.authors = @"Sara Ali";
    Book2.subjects = @" Tutorial of Telecom Billing";
    Book2.bookid = 9875701;

    SampleClass *sampleClass = [[SampleClass alloc] init];

    /* print Book1 info */
    [sampleClass printBook: Book1];
    /* Print Book2 info */
    [sampleClass printBook: Book2];
    return 0;
}
```

## 结构体指针

如下所示，我们可以以定义任何其他变量的指针的同样方式定义指向结构体的指针。

现在可以将结构体变量的地址存储在上述描述的指针变量中。在 Objective-C 中，要查找结构体变量的地址，请在结构体名称前使用 & 运算符，如下所示。

```objective-c
struct-pointer = &Book1;
```

要从指向该结构体的指针访问结构体成员，请使用 -> 运算符，如下所示。

```objective-c
struct-pointer->title;
```

让我们使用结构体指针重写上面的示例；也许这将帮助我们理解这一概念。

```objective-c
#import <Foundation/Foundation.h>

struct Books {
    NSString *title;
    NSString *authors;
    NSString *subjects;
    int bookid;
};

@interface SampleClass:NSObject
/* function-declaration */
- (void) printBook: ( struct Books * ) book ;
@end

@implementation SampleClass
- (void) printBook: ( struct Books * ) book {
    NSLog(@"Book title : %@\n", book->title);
    NSLog(@"Book authors : %@\n", book->authors);
    NSLog(@"Book subjects : %@\n", book->subjects);
    NSLog(@"Book bookid : %d\n", book->bookid);
}
@end

int main() {
    struct Books Book1; /* Declare Book1 of the type Book */
    struct Books Book2; /* Declare Book2 of the type Book */

    /* book 1 specification */
    Book1.title = @"Objective-C Programming";
    Book1.authors = @"Luka Mli";
    Book1.subjects = @" Tutorial of Objective-C Programming";
    Book1.bookid = 4387307;

    /* book 2 specification */
    Book2.title = @"Telecom Billing";
    Book2.authors = @"Sara Ali";
    Book2.subjects = @" Tutorial of Telecom Billing";
    Book2.bookid = 9875701;

    SampleClass *sampleClass = [[SampleClass alloc] init];

    /* print Book1 info by passing address of the Book1 */
    [sampleClass printBook:&Book1];

    /* print Book2 info by passing address of the Book2 */
    [sampleClass printBook:&Book2];

    return 0;
}
```

## 位段

位段允许将数据打包到结构体中。当内存或数据存储有限时，这尤其有帮助。

将多个对象打包到一个机器字中，例如，1 位标志可以被压缩。

如果外部文件格式不是标准格式，可以读取它们。例如，考虑 9 位整数。

我们可以在 Objective-C 结构体声明中通过在变量后放置位长度来实现这一点。例如，

```objective-c
struct packed_struct {
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int f4:1;
    unsigned int type:4;
    unsigned int my_int:9;
} pack;
```

在这种情况下，packed_struct 有六个成员：四个 1 位标志 f1..f3，一个 4 位 type，和一个 9 位 my_int

上述位段会由 Objective-C 自动尽可能紧凑地打包，前提是字段的最大长度小于或等于计算机的整数字长。如果不是这种情况，特定编译器可能允许字段内存重叠，而其他编译器可能将下一个字段存储在下一个字中。

## Objective-C 中的预处理器

Objective-C 预处理器是编译过程中的一个独立步骤，而不是编译器的一部分。Objective-C 预处理器只是一个文本替换工具，它通知编译器在实际编译前执行必要的预处理。Objective-C 预处理器将被称为 OPCP。

所有预处理器命令前都有一个井号 (#)。它必须是第一个非空字符，并且为了可读性，预处理器指令应从第一列开始。以下部分列出了所有关键预处理器指令。





| 序号 | 指令及描述 |
|---|---|
| 1 | #define<br>替换预处理器宏 |
| 2 | #include<br>插入来自另一文件的特定头文件。 |
| 3 | #undef<br>取消定义预处理器宏 |
| 4 | #ifdef<br>如果已定义此宏，则返回 true。 |
| 5 | #ifndef<br>如果未定义此宏，则返回 true。 |
| 6 | #if<br>检查编译时条件是否为 true。 |
| 7 | #else<br>#if 的替代方案 |
| 8 | #elif<br>在单个语句中作为 #if 的 else。 |
| 9 | #endif<br>结束预处理器条件。 |
| 10 | #error<br>将错误消息打印到 stderr。 |
| 11 | #pragma<br>使用标准化方法向编译器发出特殊命令。 |

## 预处理器示例

请参阅以下示例以更好地理解各种指令。

```c
#define MAXARRAY_LENGTH 22
```

此指令指示 OCPP 将 MAXARRAY_LENGTH 实例替换为 20。为提高可读性，请对常量使用 #define。

```objective-c
#import <Foundation/Foundation.h>
#include "myheader.h"
```

这些指令指示 OCPP 从 Foundation 框架中检索 foundation.h 并将其插入当前源文件。下一行指示 OCPP 从本地位置检索 myheader.h 并将其插入当前源文件。

```c
#undef FILE_SIZE
#define FILE_SIZE 41
```

此指令指示 OCPP 取消定义当前的 FILE_SIZE 为 41。

```c
#ifndef MESSAGE
#define MESSAGE "We wish"
#endif
```

此指令指示 OCPP 仅在 MESSAGE 未已定义时才对其进行定义。

```c
#ifdef DEBUG
/* Our debugging statements here.. */
#endif
```

如果已定义 DEBUG，此指令指示 OCPP 处理包含的语句。如果在编译期间将 -DDEBUG 选项传递给 gcc 编译器，则此操作至关重要。这定义了 DEBUG，允许我们在编译期间开启和关闭调试。

## 预定义宏

ANSI C 中定义了多个宏。尽管每个宏都可用于编程，但预定义宏不会直接修改。

| 序号 | 宏及描述 |
|---|---|
| 1 | __DATE__<br>当前日期，格式为字符常量 "MMM DD YYYY" |
| 2 | __TIME__<br>当前时间，格式为字符常量 "HH:MM:SS" |
| 3 | __FILE__<br>包含当前文件名的字符串常量。 |
| 4 | __LINE__<br>包含当前行号的十进制常量。 |
| 5 | __STDC__<br>当编译器符合 ANSI 标准时定义为 1。 |

请参阅以下示例：

```objective-c
#import <Foundation/Foundation.h>

int main() {
    NSLog(@"The File :%s\n", __FILE__ );
    NSLog(@"The Date :%s\n", __DATE__ );
    NSLog(@"The Time :%s\n", __TIME__ );
    NSLog(@"The Line :%d\n", __LINE__ );
    NSLog(@"ANSI :%d\n", __STDC__ );
    return 0;
}
```

## 预处理器运算符

为了帮助我们构建宏，Objective-C 预处理器提供了以下运算符。

### 宏延续 (\)

宏通常必须局限于单行。在 Objective-C 中使用宏延续运算符来延续超出单行长度的宏。例如，

```objective-c
#define message_for(x, y) \
NSLog(@"#x " and " #y ": We miss you\n")
```

### 字符串化 (#)

字符串化或井号运算符 ("#") 在宏定义中使用时，将宏参数转换为字符串常量。在带有预定义参数或参数列表的宏中使用此运算符。例如，

```objective-c
#import <Foundation/Foundation.h>
```

```objective-c
#define message_for(x, y) \
NSLog(@"#x " and " #y ": We miss you\n")
```

```objective-c
int main(void) {
    message_for(Carole, Debra);
    return 0;
}
```

### 标记粘贴 (##)

标记粘贴运算符 (##) 将宏声明中的两个参数连接起来。它使宏规范中的两个不同标记合并为一个标记。例如，

```objective-c
#import <Foundation/Foundation.h>
```

```objective-c
#define tokenparser(n) NSLog (@"token" #n " = %d",
token##n)

int main(void) {
    int token24 = 60;

    tokenparser(24);
    return 0;
}
```

### defined() 运算符

预处理器 defined 运算符用于常量表达式中，以验证标识符是否使用 #define 定义。如果提供的标识符已定义（非零），则值为 true。如果未指定符号（零），则值为 false。以下是 defined 运算符的定义：

```objective-c
#import <Foundation/Foundation.h>

#if !defined (MESSAGE)
#define MESSAGE "We wish"
#endif

int main(void) {
    NSLog(@"Here message is: %s\n", MESSAGE);
    return 0;
}
```

## 参数化宏

使用参数化宏模拟函数是 OCP 最强大的功能之一。例如，我们可能有以下代码来对数字求平方：

```c
int square(int a) {
    return a * a;
}
```

我们可以使用宏修改前面的代码，如下所示：

```c
#define square(a) ((a) * (a))
```

在使用之前，带参数的宏必须使用 #define 指令指定。用括号括起来的参数列表必须紧跟在宏名称之后。宏名称和左括号之间不允许有空格。例如，

```objective-c
#import <Foundation/Foundation.h>

#define MAX(x,y) ( (x) > (y) ? (x) : (y) )

int main(void) {
    NSLog(@"The Max between 30 and 20 is %d\n", MAX(20,
    30));
    return 0;
}
```

## Objective-C 中的 typedef

Objective-C 编程语言包含用于重命名类型的 typedef 关键字。以下示例说明如何为单字节数字定义术语 BYTE：

```c
typedef unsigned char BYTE;
```

进行此类型定义后，标识符 BYTE 可用作 unsigned char 类型的缩写，例如：

```c
BYTE by1, by2;
```

按照惯例，这些定义使用大写字母，以提醒用户类型名称只是一个符号缩写。但是，也可以使用小写字母，如下所示。

```c
typedef unsigned char byte;
```

我们也可以使用 typedef 为用户定义的数据类型指定名称。例如，我们可以将 typedef 与结构体一起用于构建新数据类型，然后使用该数据类型声明结构体变量，如下所示。

```objective-c
#import <Foundation/Foundation.h>

typedef struct Books {
    NSString *title;
    NSString *authors;
    NSString *subjects;
    int bookid;
} Book;

int main() {
    Book book;
    book.title = @"Objective-C Programming";
    book.authors = @"TutorialsPoint";
    book.subjects = @"Programming-tutorial";
    book.bookid = 200;

    NSLog(@"Book title : %@\n", book.title);
    NSLog(@"Book authors : %@\n", book.authors);
    NSLog(@"Book subjects : %@\n", book.subjects);
    NSLog(@"Book Id : %d\n", book.bookid);

    return 0;
}
```

## typedef 与 #define

#define 是 Objective-C 指令，用于为各种数据类型声明别名，与 typedef 类似，但存在以下差异：

- Typedef 只能为类型提供符号名称，但 #define 也可用于为值定义别名，例如将 1 定义为 ONE 等。
- 编译器解释 typedef 声明，而预处理器处理 #define 语句。

以下是 #define 最基本的用法。

```objective-c
#import <Foundation/Foundation.h>

#define TRUE 1
#define FALSE 0

int main () {
    NSLog( @"The Value of TRUE : %d\n", TRUE);
    NSLog( @"The Value of FALSE : %d\n", FALSE);

    return 0;
}
```

## Objective-C 中的类型转换

类型转换是将变量从一种数据类型转换为另一种数据类型的方法。例如，如果我们想将长数字转换为基本整数，可以使用将 long 转换为 int 的类型转换。如下所示，我们可以显式使用转换运算符将值从一种类型更改为另一种类型。

```c
(typename) expression
```

在 Objective-C 中，我们经常使用 CGFloat 进行浮点运算，它在 32 位情况下源自基本类型 float，在 64 位情况下源自 double。请参阅以下示例，其中转换运算符在浮点运算中将一个整数变量除以另一个整数变量：

```objective-c
#import <Foundation/Foundation.h>

int main() {
    int sum = 27, count = 15;
    CGFloat mean;

    mean = (CGFloat) sum / count;
    NSLog(@"The Value of mean : %f\n", mean );

    return 0;
}
```

请注意，转换运算符的优先级高于除法运算符。因此，sum 值首先更改为 double 类型，然后再除以 count，返回 double 值。

类型转换可以是隐式的（由编译器自动完成）或显式的（使用转换运算符显式表达）。当需要类型转换时，使用转换运算符被视为良好的编程实践。

## 整型提升

整型提升是指将比 int 或 unsigned int “更小”的整数类型值提升到 int 或 unsigned int。考虑将字符与 int 相加。

```objective-c
#import <Foundation/Foundation.h>

int main() {
```





## 通常算术转换

通常算术转换会隐式执行，以将其值转换为通用类型。如果操作数仍为多种类型，编译器会将它们转换为以下层次结构中位置最高的类型。

- long double
- double
- float
- unsigned long long
- long long
- unsigned long
- long
- unsigned int
- int

通常算术转换。

赋值运算符和逻辑运算符 && 和 || 不会执行标准算术转换。为进一步理解该概念，请参考以下示例。

```objective-c
int x = 27;
char c = 'c';
int sum;
sum = x + c;
NSLog(@"The Value of sum : %d\n", sum );
return 0;
}
```

## Objective-C 中的日志处理

在本节中，我们将描述日志处理并提供适当的示例。

### NSLog 方法

我们在 Objective-C 编程语言中使用 NSLog 函数打印日志，该函数最初在 Hello World 示例中使用。请参考一段简单的代码，它打印“Hello Everyone”这几个词。

```objective-c
#import <Foundation/Foundation.h>

int main() {
    int x = 27;
    char c = 'c';
    CGFloat sum;
    sum = x + c;
    NSLog(@"The Value of sum : %f\n", sum );
    return 0;
}
```

### 在实时应用中禁用日志

由于我们在应用程序中使用了 NSLog，日志会被写入设备日志，在正式版构建中这并不好。因此，我们采用类型定义来打印日志，如下所示。

```objective-c
#import <Foundation/Foundation.h>

#if DEBUG == 0
#define DebugLog(...)
#elif DEBUG == 1
#define DebugLog(...) NSLog(__VA_ARGS__)
#endif

int main() {
    DebugLog(@"Debug log, our custom addition gets \\
    printed during the debug only" );
    NSLog(@"The NSLog gets printed always" );
    return 0;
}
```

## Objective-C 中的错误处理

Objective-C 编程中的错误处理通过 Foundation 框架的 NSError 类进行处理。

NSError 对象比错误代码或错误文本具有更详细且可扩展的错误信息。NSError 对象具有三个基本属性：错误域（由字符串表示）、特定于域的错误代码，以及提供应用程序特定信息的用户信息字典。

### NSError

NSError 对象用于 Objective-C 程序中，以提供用户应知晓的运行时故障信息。通常，程序会在对话框或表单中显示此错误信息。然而，它也可能解释数据，并要么请求用户尝试从错误中恢复，要么自行尝试修复问题。

NSError 对象包含：

- 域：错误域不能为 nil，可以是预设的 NSError 域之一，也可以是指定新域的任意字符串。
- 代码：错误代码。
- 用户信息：错误的 userInfo 字典，可能为 null。

以下示例演示如何生成自定义错误。

```objective-c
NSString *domain = @"com.MyCompany.MyApplication.
ErrorDomain";
NSString *desc = NSLocalizedString(@"Unable to
complete process", @"");
NSDictionary *userInfo = @{ NSLocalizedDescriptionKey
: desc };
NSError *error = [NSError errorWithDomain:domain
code:-101 userInfo:userInfo];
```

以下是上述示例中提到的错误的完整代码，该错误作为指针引用传递：

```objective-c
#import <Foundation/Foundation.h>
@interface SampleClass:NSObject

-(NSString *) getEmployeeNameForID: (int) id
withError: (NSError **)errorPtr;
@end

@implementation SampleClass
-(NSString *) getEmployeeNameForID: (int) id
withError: (NSError **)errorPtr {
if (id == 1) {
return @"Employee Test-Name";
} else {
NSString *domain = @"com.MyCompany.
MyApplication.ErrorDomain";
NSString *desc = @"Unable to complete process";
NSDictionary *userInfo = [[NSDictionary alloc]
initWithObjectsAndKeys:desc,
@"NSLocalizedDescriptionKey",NULL];
*errorPtr = [NSError errorWithDomain:domain
code:-101
userInfo:userInfo];
return @"";
}
}
@end

int main() {
NSAutoreleasePool * pool = [[NSAutoreleasePool
alloc] init];
SampleClass *sampleclass = [[SampleClass alloc]
init];
NSError *error = nil;
NSString *name1 = [sampleClass
getEmployeeNameForID:1 withError:&error];
if(error) {
NSLog(@"Error-finding Name1: %@",error);
} else {
NSLog(@"Name1: %@",name1);
}
error = nil;
NSString *name2 = [sampleClass
getEmployeeNameForID:2 withError:&error];

if(error) {
    NSLog(@"Error-finding Name2: %@",error);
} else {
    NSLog(@"Name2: %@",name2);
}

[pool drain];

return 0;
}
```

## 命令行参数

当执行 Objective-C 程序时，可以从命令行向其提供特定值。这些数据称为命令行参数，对您的程序非常有帮助，特别是当我们希望从外部控制程序，而不是将这些值硬编码在代码中时。

命令行参数通过 main() 函数的参数进行处理，其中 argc 是提供的参数数量，argv[] 是指向传递给程序的每个参数的指针数组。以下是一个简单示例，用于检查命令行参数并采取相应操作。

```objective-c
#import <Foundation/Foundation.h>

int main( int argc, char *argv[] ) {
   if( argc == 3 ) {
      NSLog(@"Argument supplied is %s\n", argv[1]);
   } else if( argc > 3 ) {
      NSLog(@"supplied too many arguments.\n");
   } else {
      NSLog(@"One argument expected.\n");
   }
}
```

当使用单个参数（例如 "testing"）构建并运行前面的代码时，结果如下：

提供的参数是 testing。

当使用两个参数（例如 testing1 和 testing2）构建并运行以下代码时，将获得以下结果：

提供的参数太多。

当代码在没有任何参数的情况下构建并执行时，将获得以下结果：

预期一个参数。

应注意，argv[0] 包含程序名称，argv[1] 是对所提供的第一个命令行参数的引用，argv[n] 是最后一个参数。如果未提供参数，argc 设置为 1；否则，如果提供了一个参数，argc 设置为 3。

空格分隔所有命令行参数。但是，如果参数包含空格，可以通过将其放在双引号“”或单引号’’中来传递。让我们重写上面的示例，这次打印程序名称并将命令行参数放在双引号内传递：

```objective-c
#import <Foundation/Foundation.h>

int main( int argc, char *argv[] ) {
   NSLog(@"Program is %s\n", argv[0] );

   if( argc == 3 ) {
      NSLog(@"Argument supplied is %s\n", argv[1] );
   } else if( argc > 3 ) {
      NSLog(@"supplied too many arguments.\n");
   } else {
      NSLog(@"One argument expected.\n");
   }

   return 0;
}
```

本章对环境设置、基本语法、数据类型、循环、函数、字符串和错误处理进行了速成教程。

## 参考文献

- 1. Objective-C 教程 - https://www.tutorialspoint.com/objective_c/index.htm，访问于 2022 年 5 月 4 日。
- 2. 关于 Objective-C - https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html，访问于 2022 年 5 月 4 日。
- 3. C 与 Objective-C 的区别 - https://www.geeksforgeeks.org/difference-between-c-and-objective-c/，访问于 2022 年 5 月 4 日。
- 4. Objective-C - https://educationecosystem.com/guides/programming/objective-c/history，访问于 2022 年 5 月 4 日。
- 5. Objective-C 中的面向对象编程 - https://medium.com/ios-objective-creation/lesson-1-introduction-to-objective-c-programming-221f5fe71172，访问于 2022 年 5 月 4 日。

# Objective-C 中的 OOP

## 本章内容

- 对象和类
- 类模式和簇
- 对象属性
- 其他 OOP

在上一章中，我们讨论了 Objective-C 的速成课程，在本章中，我们将介绍 OOP 的概念。

## 面向对象编程

作为人类，我们不断面临必须解释的数据和感知。我们必须将底层结构与表面特征分开，并识别正在起作用的关键关系。抽象解释原因和后果，揭示模式和框架，并区分相关与不相关的内容。面向对象为您所处理的数据提供了一种抽象；此外，它在数据和对数据执行的操作之间提供了具体的分组——赋予数据行为。

## 操作与数据

在编程语言中，数据和对数据的操作通常被分开。除非操作影响它，否则数据是静态且不可变的。





作用于数据的过程和函数本身没有永久状态；它们仅用于影响数据。

这种分离当然基于计算机的运作方式，因此不是你可以轻率忽视的东西。它构成了我们劳作的背景，正如物质与能量、名词与动词之间的差异一样。所有程序员，即使是面向对象程序员，也必须在某个时点指定其程序将使用的数据结构以及将对数据进行操作的函数。

在像 C 这样的过程式编程语言中，情况就是如此。语言可能提供多种数据和函数组织形式，但它不会划分世界。设计的基本部分是函数和数据结构。

面向对象编程在更高层次上重构世界，而非质疑它。它将过程和数据划分为对象，然后组合成有组织的网络以生成完整程序。对象和对象交互是面向对象编程语言的基本设计组件。

每个对象都包含状态（数据）和行为（对数据的操作）。在这方面，它们与传统的实体事物相似。机械物品，如怀表或钢琴，可以轻易体现状态和行为。但实际上几乎所有旨在执行任务的事物都如此。即使是没有移动元素的基本对象，例如瓶子，也将状态（瓶中液体的量、是否打开、内容物的温度）与行为（以各种流速释放内容物、打开或关闭、承受高温或低温的能力）结合在一起。

事物的力量和吸引力来源于它们与现实事物的相似性。它们不仅可以表示现实世界的组件，还可以作为软件组件执行指定任务。

## 实现与接口

我们必须能够掌握抽象并在程序设计中表达它们，以创建程序。编程语言的作用是协助我们完成这一任务。语言应通过允许你揭示事物运作方式的抽象表示，使创新和设计更加容易。它应允许我们在编写的代码中具体化我们的思想。表面细节不应掩盖程序的架构。

所有编程语言都有表达抽象的工具。本质上，这些工具是收集实现细节、隐藏它们并为其提供共同接口的方法，就像机械物品将其接口与实现分离一样。

结构和函数是 C 语言的主要抽象单元。两者都以各种方式隐藏实现组件：

C 结构将数据片段聚合为更大的单元，这些单元在数据端可以被视为独立实体。虽然某些程序必须深入结构并单独修改字段，但大多数程序可以将其视为单一实体，而非组件的集合，而是这些元素的总和。由于一个结构可以包含其他结构，可以从更简单的层次构建复杂的信息安排。

在现代 C 中，结构的字段拥有自己的命名空间，因此它们的名称不会与结构外同名数据对象冲突。将实现细节排除在接口之外需要对程序命名空间进行划分。考虑一下为大型程序中的每个数据项赋予唯一名称，同时确保新名称不与现有名称冲突的巨大挑战。

函数封装了经常使用的活动，无需在过程式世界中重新实现。就像函数局部的数据项一样，结构内部的字段也受其命名空间保护。复杂动作由更简单的元素创建，因为函数可以引用（调用）其他函数。

函数被重复使用。定义后可以被调用任意次数，而无需再考虑实现。最常用的函数可以分组到库中并用于各种应用程序。用户只需要函数接口，而不需要源代码。

函数与数据组件不同，不划分为不同的命名空间。每个函数必须有自己的名称。虽然函数本身是可重用的，但名称不是。

尽管 C 结构和函数可以表达大型抽象，但它们保持了数据与数据操作之间的分离。在过程式编程语言中，最杰出的抽象层级仍然位于数据与操作分隔的某一侧。计算机的运作方式始终反映在你创建的应用程序中。

面向对象编程语言并未放弃结构和函数的任何优点；相反，它们添加了一个更高级别的抽象单元，用于隐藏函数与其数据之间的交互。

假设你有一组与特定数据结构交互的函数。你希望通过尽可能从接口中移除结构来使这些函数易于使用。因此，你添加了几个额外函数来帮助处理数据。这些函数负责为数据结构分配内存、初始化它、从中检索信息、更改其中的值、保持其更新以及清除其内存。Objective-C 的用户只需调用函数并向其提供结构即可。

由于这些修改，结构已成为一个不透明标记，其他程序员永远不需要查看其内部。他们可以专注于函数，而不是数据组织。你已经开始制作一个对象的过程。

下一步是在编程语言中实现此概念并完全隐藏数据结构，使其不需要在函数之间传递。向消费者暴露的只有功能接口；数据成为内部实现细节。用户可以根据对象的行为来构思对象，因为它们封装（隐藏）了数据。

由于这一阶段，函数的接口已大大简化。调用者不需要了解它们的工作原理（使用什么数据）。现在可以将其归类为一个对象。

所有可以访问秘密数据结构的函数都被分组。因此，对象不仅仅是随机函数的集合；它是由共同数据支持的关联行为集合。要使用对象的函数，我们必须先构建对象（赋予其内部数据结构），然后告诉它应该执行的函数。你开始思考对象的整体功能，而不是单个函数。

学习面向对象编程的关键在于从思考函数和数据结构转向思考对象行为。起初可能会觉得奇怪，但随着你获得面向对象编程的专业知识，我们会发现这是一种更自然的思维方式。列表、容器、表格、控制器，甚至管理器，在编程中都类似于现实世界的对象。使用编程对象作为示例只是自然地扩展了这一比较。

编程语言允许我们编码的抽象类型可用于评估它。无关紧要的问题不应分散我们的注意力，也不应强迫我们使用与我们试图描绘的现实不符的语言来解释自己。

例如，如果你必须不断关注将正确数据与正确方法匹配的事务，你就被迫始终在低级实现层面上了解完整程序。虽然我们仍然可以创建高度抽象的程序，但从概念到实现的过渡可能具有挑战性，并且随着程序变得更加复杂，会变得越来越棘手。

面向对象编程语言通过提供更高程度的抽象，为我们提供了更丰富的词汇和更丰富的工作模型。

## 对象模型

面向对象编程的洞见在于将状态和行为数据及数据操作集成到一个高级单元（对象）中，并提供语言支持。一组相关函数和执行这些函数的数据结构构成一个对象。在 Objective-C 中，函数称为对象的方法，数据结构的字段称为其实例变量。

![](img/71198cb7d44aaff73322e67f971b537e_91_0.png)

对象模型。

如果我们曾经处理过具有挑战性的编程问题，我们的设计肯定包含了一组针对特定类型数据的隐式“对象”函数，而无需语言支持。面向对象编程使这些函数组变得清晰，并允许我们思考组而不是其组件。唯一



访问对象数据的方式，因此也是唯一接口，是通过其方法。

当状态和行为结合在单一事物中时，它就比单独的任何一个更多；整体大于部分之和。对象是一个自包含的“子程序”，对特定功能区域拥有控制权。它可以作为更大程序设计中功能齐全的模块化组件运作。

例如，如果我们要创建模拟住宅用水的软件，可能会创建对象来表示供水系统的各个组件。一个例子是 Faucet 对象，它具有启动和停止水流、调节流量、返回特定时期内消耗的水量等方法。Faucet 对象需要实例变量来跟踪水龙头是打开还是关闭、正在使用多少水以及水从哪里来，以执行此功能。

程序化的 Faucet 对象可能比真实的水龙头更智能（它就像一个带有许多仪表和仪器的机械水龙头）。但是，像任何其他系统组件一样，真正的水龙头既有状态也有行为。我们需要像对象这样的编程单元，它们混合状态和行为，才能成功地表示一个系统。

程序由一组相互连接、共同解决拼图碎片的项目组成（如下图所示）。每个对象在程序的总体架构中都有定义的位置，并可以与其他对象连接。对象通过消息进行交互，消息是执行方法的请求。

![](img/71198cb7d44aaff73322e67f971b537e_92_0.png)

对象中的网络。

网络中的对象不会相同。除了 Faucet 对象，模拟用水的程序可能还包括将水输送到水龙头的 Pipe 对象和控制管道之间流量的 Valve 对象。可能有一个 Building 对象来协调管道、阀门和水龙头的系统，一些可以开关阀门的 Appliance 对象（相当于洗碗机、马桶和洗衣机），以及一些 User 对象来操作设备和水龙头。当 Objective-C 中的 Building 对象被问及正在使用多少水时，它可能会向每个 Faucet 和 Valve 对象请求信息。当用户打开设备时，它必须先打开阀门以获得所需的水。

## 消息传递的隐喻

每种编程范式都有自己的一套术语和隐喻。面向对象编程的词汇鼓励你从独特的视角考虑程序中发生的事情。

例如，人们很容易将事物视为具有类似人类动机和能力的行为者。很容易谈论对象在场景中决定做什么、向其他对象请求信息、内省以获取所需信息、将责任转移给另一个对象或管理进程。

这个隐喻要求你将对象视为执行其方法，而不是像在过程式编程语言中那样由函数或方法来完成工作。对象是程序行动的代理人，而不是状态和行为的被动容器。

这个隐喻非常有用。对象在某种程度上类似于演员：它在程序的总体设计中有特定的工作要执行。在这个角色中，它可以相对独立于其他组件工作。它与其他执行其功能的事物进行交互，但它是自包含的，可以独立运行。它不能偏离剧本，就像舞台上的演员一样，但它扮演的角色可能多样而复杂。

对象作为行为者与面向对象编程的主要隐喻非常契合，即对象通过消息进行交互。我们不是像执行函数一样执行方法，而是向对象发送消息，要求它执行其中一个方法。

这个隐喻引导出一种关于方法和对象的有益思考方式；然而，需要一些时间来适应。它将过程与其操作的特定数据隔离开来，而是关注行为。例如，在面向对象编程接口中，start 方法可能启动一个操作，archive 方法和 draw 方法可能输出一个图像。方法名称不会告诉你启动了哪个动作、保存了哪些信息或绘制了哪张图片。这些过程可能由不同的对象以不同方式执行。

因此，方法是抽象活动的词汇。要使其中一种行为具体化，必须将方法与对象关联。这是通过将对象指定为消息的接收者来实现的。启动的过程、归档的数据和渲染的图片都由你选择作为接收者的项目决定。

方法通过特定的接收者调用，因为它们是对象（方法的所有者和方法将作用的数据结构）。相同的过程可能由不同的接收者以不同方式实现。因此，各种接收者可能对相同的消息做出不同响应。消息的结果不能仅根据消息或方法名称来确定；它还依赖于接收消息的对象。

消息传递隐喻很好地捕捉了这样一个概念：通过将消息（请求的行为）与接收者（可以响应请求的方法的所有者）分开，可以将行为从其特定实现中抽象出来。

Objective-C 为设计面向对象的 iOS iPad 应用程序提供了相当大的支持。但是，面向对象编程领域非常广阔。毫不夸张地说，关于这个主题已经写了整卷书。因此，对面向对象软件开发的全面回顾超出了本书的范围。相反，我们将在描述该概念在 Objective-C 应用程序开发中的应用之前，介绍面向对象编程的基本概念。同样，虽然我们旨在提供本章所需的基本知识，但如果我们不熟悉 Objective-C 编程，我们建议阅读 Objective-C 2.0 Essentials 的副本。

Objective-C 编程语言的主要目标是向 C 编程语言添加面向对象特性，类（也称为用户定义类型）是支持面向对象编程的 Objective-C 的核心特性。

类用于指定对象的形式，并将数据表示和数据操作方法组合成一个单一包。类的成员是包含在其中的数据和方法。

## Objective-C 的特性

- @interface 和 @implementation 是定义类的两个部分。
- 几乎所有东西都采用对象的形式。
- 对象通常被称为接收者，因为它们接收消息。
- 实例变量存在于对象中。
- 对象和实例变量中存在作用域。
- 类隐藏对象的实现。
- 属性用于让其他类访问类实例变量。

## Objective-C 类的定义

当你创建类时，我们为数据类型创建了一个蓝图。这不定义任何数据，但它确实定义了类名的含义，即类对象将由什么组成以及对其执行什么操作。

@interface 关键字后面跟着接口（类）名称和类主体，由一对花括号括起来。Objective-C 中的所有类都派生自基类 NSObject。所有 Objective-C 类都从它派生。它包括基本内存分配和初始化方法。例如，使用关键字 class，我们定义了 Box 数据类型如下：

```
@interface Box:NSObject {
    //Instance-variables
    double length;    // box Length
    double breadth;   // box Breadth
}
@property(nonatomic, readwrite) double height; // Property
@end
```



## 分配和初始化 Objective-C 对象

类为对象提供蓝图；因此对象是由类形成的。我们定义类的对象的方式与声明基本类型变量的方式相同。以下语句声明了两个 Box 对象。

```
Box box1 = [[Box alloc] init]; // Create the box1 object of the type Box
Box box2 = [[Box alloc] init]; // Create the box2 object of the type Box
```

## 访问数据成员

直接成员访问运算符用于访问类对象的属性（.）。为了说明，请考虑以下示例：

```
#import <Foundation/Foundation.h>

@interface Box:NSObject {
    double length; // box Length
    double breadth; // box Breadth
    double height; // box Height
}

@property(nonatomic, readwrite) double height; //
Property
-(double) volume;
@end

@implementation Box

@synthesize height;

-(id)init {
    self = [super init];
    length = 2.0;
    breadth = 2.0;
    return self;
}

-(double) volume {
    return length*breadth*height;
}
```

@end
int main() {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Box *box1 = [[Box alloc] init]; // Create the box1 object of the type Box
    Box *box2 = [[Box alloc] init]; // Create the box2 object of the type Box
    double volume = 0.0; // Store volume of box here
    // box1 specification
    box1.height = 6.0;
    // box2 specification
    box2.height = 12.0;
    // volume of the box 1
    volume = [box1 volume];
    NSLog(@"Volume of the Box1 : %f", volume);
    // volume of the box 2
    volume = [box2 volume];
    NSLog(@"Volume of the Box2 : %f", volume);
    [pool drain];
    return 0;
}
```

## 属性

- 在 Objective-C 中，属性确保类的实例变量可以从类外部访问。
- 以下是属性声明的各个部分。
- @property 是启动属性的关键字。
- 其后跟访问说明符，例如 nonatomic、atomic、readwrite、readonly、strong、unsafe unretained 和 weak。这取决于变量的类型。我们可以对任何指针类型使用 unsafe unretained、strong 或 weak。我们也可以对其他类型使用 readwrite 或 readonly。
- 变量的数据类型紧随其后。
- 分号最终结束属性名。
- 在实现类中，我们可以添加 synthesize 语句。但是，在最新版本的 Xcode 中，程序会处理合成，不再需要合成语句。

访问类实例变量的唯一方式是通过属性。对于属性，getter 和 setter 方法会在内部构建。

例如，考虑属性 @property (nonatomic, readonly) BOOL isDone。setter 和 getter 已在内部构建，如下所示。

```
- (void) setIsDone:(BOOL)isDone;
- (BOOL) isDone;
```

## 模块化

对 Objective-C 程序员来说，模块只不过是包含源代码的文件。将大型（甚至不是很大的）程序分解为可管理的片段的实用技术是将其拆分为单独的文件。每个项目都可以单独处理和编译，然后在程序完成后连接。

使用静态存储类说明符将名称的范围限制在声明它们的文件中，可以提高源模块的独立性。这种模块是文件系统定义的单元。它是源代码的容器，而不是逻辑语言单元。每个程序员决定容器中放入什么。我们不必使用它们来将逻辑上相似的代码片段分组。你可以把袜子放在一个抽屉里，内衣放在另一个抽屉里，依此类推，或者使用另一种组织系统，或者把所有东西都混在一起。

面向对象编程语言允许我们使用文件容器来存放源代码，但它们还有一个称为类定义的逻辑模块。正如你所预料的，每个类通常在其自己的源文件中指定。逻辑模块与容器模块配对。

例如，在 Objective-C 中，Valve 类中与 Pipe 对象交互的组件可以定义在与 Pipe 类相同的文件中，从而为与 Pipe 相关的代码创建一个容器模块，并将 Valve 类分割为多个文件。无论源代码位于多少个文件中，Valve 类定义仍将作为程序结构中的模块单元工作。它仍将是一个逻辑模块。

在“抽象过程”下，使类定义成为语言逻辑组件的机制将被深入探讨。

## 可重用性

在 Objective-C 中，面向对象编程的主要目标之一是使你创建的代码尽可能可重用——让它服务于许多不同的场景和应用程序——这样你就不必重新实现以前做过的东西，即使只是略有不同。

以下因素会影响可重用性：代码的稳定性和无错误程度；文档的清晰程度；编程接口的简单性和易用性；代码完成其工作的效率；功能集的完整性。

这些考虑不仅限于对象模型。它们用于确定任何代码的可重用性，包括标准 C 函数和类声明。例如，高效且文档完善的函数比未记录且不可靠的函数更具可重用性。

尽管如此，广泛的比较表明，类定义以函数不具备的方式有利于可重用代码。有很多方法可以使函数更具可重用性，例如将数据作为参数传递，而不是假设特定的全局变量。尽管如此，只有极小部分函数会超出其开发目的而被扩展。至少在三个方面，它们的可重用性受到设计的限制：

- 函数的名称是全局的；每个函数必须有自己的名称（除了声明为 static 的函数）。这种命名限制使得在开发复杂系统时难以大量依赖库代码。编程接口将难以理解且非常庞大，以至于重大的概括将难以表达。

相比之下，类可以共享编程接口。当反复使用相同的命名约定时，大量功能被打包到一个紧凑且易于理解的接口中。

- 函数是从库中逐个选择的。程序员决定选择他们需要的特定函数。
- 另一方面，对象是功能捆绑包，而不是单独的方法和实例变量。Objective-C 面向对象库的用户不会在拼凑问题答案时陷入困境，因为它们提供集成服务。

函数通常与为特定应用程序创建的唯一数据结构相关联。数据和函数交互是接口不可避免的方面。只有那些同意使用与函数参数相同的数据结构的人才会发现它有益。

对象没有这个困难，因为它隐藏了其数据。这是类比函数更容易被重用的主要原因之一。

对象的数据受到保护，不会被程序的任何其他部分访问。因此，方法可以依赖其可靠性。它们可以确信数据没有因外部访问而变得不合理或不可用。因此，提供给对象的数据结构比传递给函数的数据结构更可靠，方法可以更多地依赖它。因此，可重用的方法易于开发。

类也可以重新实现以使用新的数据结构而不更改其接口，因为对象的数据是隐藏的。所有使用该类的应用程序都可以更新到新版本而无需重新编程；不需要源代码更改。

## Objective-C 中的继承

从熟悉的事物开始是传达不熟悉事物的最简单方法。如果我们在描述一名水手，我们的听众熟悉帆船会有所帮助。假设我们在解释大键琴的工作原理。如果我们可以假设我们的听众见过钢琴内部或听过吉他演奏，或者至少熟悉乐器的概念，那将很有帮助。

如果我们想描述一种新的对象，情况也是如此；从现有对象的定义开始可以简化描述。

鉴于此，面向对象编程语言允许我们基于现有类来定义新类。超类是基类，而子类是新类。子类规范中只指定子类与超类的不同之处；其他一切都假设相同。





在面向对象编程中，继承是最重要的概念之一。Objective-C 中的继承允许我们根据另一个类来定义一个类，从而使应用程序的开发和维护更加容易。这也允许代码功能的重用和快速实现。

在创建类时，程序员无需开发全新的数据成员和成员函数，而是可以指定新类应继承现有类的成员。旧类称为基类，而新类称为派生类。

继承的概念建立了一种连接——例如，哺乳动物是一种动物，狗是一种哺乳动物，狗是一种动物，等等。

## 基类和派生类

Objective-C 仅支持多级继承，这意味着它可能只有一个基类，但支持多级继承。所有 Objective-C 类都派生自超类 NSObject。

```
@interface derivedclass: baseclass
```

请参考基类 Person 及其派生类 Employee 的以下示例：

```
#import <Foundation/Foundation.h>
```

```
@interface Person : NSObject {
 NSString *personName;
 NSInteger personAge;
 }
```

```
- (id)initWithName:(NSString *)name andAge:(NSInteger)age;
- (void)print;
```

```
@end
```

```
@implementation Person

- (id)initWithName:(NSString *)name andAge:(NSInteger)age
{
    personName = name;
    personAge = age;
    return self;
}

- (void)print {
    NSLog(@"The Name is: %@", personName);
    NSLog(@"The Age is: %ld", personAge);
}

@end
```

```
@interface Employee : Person {
    NSString *employeeEducation;
}

- (id)initWithName:(NSString *)name andAge:(NSInteger)age
    andEducation:(NSString *)education;
- (void)print;
@end
```

```
@implementation Employee

- (id)initWithName:(NSString *)name andAge:(NSInteger)age
    andEducation:(NSString *)education {
    personName = name;
    personAge = age;
    employeeEducation = education;
    return self;
}

- (void)print {
    NSLog(@"The Name is: %@", personName);
    NSLog(@"The Age is: %ld", personAge);
    NSLog(@"Education: %@", employeeEducation);
}

@end
```

```
int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
    alloc] init];
    NSLog(@"The Base class Person Object");
    Person *person = [[Person alloc]
    initWithName:@"Rajat" andAge:15];
    [person print];
    NSLog(@"Inherited Class Employee Object");
    Employee *employee = [[Employee alloc]
    initWithName:@"Rajat"
    andAge:15 andEducation:@"BA"];
    [employee print];
    [pool drain];
    return 0;
}
```

## 访问控制与继承

如果在接口类中定义派生类，则它可以访问基类的所有私有成员，但无法访问在实现文件中定义的成员。

不同的访问权限类型根据谁可以访问它们，总结如下。

除下文所述情况外，派生类继承基类的所有方法和变量。

- 在实现文件中借助扩展声明的变量不可访问。
- 在实现文件中借助扩展声明的方法不可访问。
- 如果继承的类实现了基类方法，则运行派生类方法。

## 类层次结构

Objective-C 中的任何类都可以用作定义新类的超类。一个类可以是另一个类的子类，同时也是其子类的超类。因此，任意数量的类可以链接在继承层次结构中，如图所示。

![](img/71198cb7d44aaff73322e67f971b537e_103_0.png)

继承层次结构。

从熟悉的事物入手是传达陌生事物最直接的方法。如果我们在描述一艘顶帆船，听众如果熟悉帆船就会有所帮助。假设我们在解释羽管键琴的工作原理，那么假设听众见过钢琴内部或听过吉他演奏，或者至少熟悉乐器的概念，将会很有帮助。

如果我们想描述一种新的对象，情况也是如此；从现有对象的定义入手可以简化描述。

基于此，面向对象编程语言允许我们基于现有类来定义新类。超类是基类，而子类是新类。子类规范中仅指定子类与超类的不同之处；其余部分默认相同。

## 子类定义

子类可以通过三种方式更新其从超类继承的定义。

它可以向继承的类定义中添加额外的方法和实例变量。创建子类最典型的动机是解决问题。如果方法需要，子类始终会添加额外的方法和实例变量。

在 Objective-C 中用新方法替换现有方法可能会改变其继承的行为。这只需创建一个与继承方法同名的新方法即可实现。新版本优先于旧版本。（继承的方法对定义它的类以及继承它的任何类仍然有效。）

它可以通过用新方法替换现有方法来改进或扩展其继承的行为，但通过将旧方法集成到新方法中来保留旧方法。在新方法的主体中，子类发送消息以执行旧版本。继承链中的每个类都可能以某种方式影响方法的行为。例如，类 D 可以重写类 C 中指定的方法并集成 C 的版本，而 C 的版本则包含在根类中声明的版本，如图所示。

子类倾向于完善超类的定义，使其更加具体和专业化。它们不是减少代码，而是添加并偶尔更改代码。值得注意的是，在大多数情况下，无法删除或重写方法和实例变量。

## 动态性

程序将占用多少内存的问题曾在源代码构建和链接时解决。程序一启动，就会获得其所需的全部 RAM。此内存无法扩展或收缩。

回顾过去，很明显这是一个重大限制。它限制了程序的构建方式以及程序能执行的操作。它不仅限制了编程方法，还限制了设计。像 malloc 这样在程序运行时动态分配内存的方法的出现，打开了以前无法想象的可能性。

编译时和链接时的限制具有限制性，因为它们要求基于程序员源代码中发现的信息做出决策，而不是基于程序运行时从用户处获得的信息。

尽管动态内存分配消除了其中一种限制，但许多其他限制依然存在，与静态内存分配一样具有限制性。例如，在构建时，构成应用程序的部分必须与数据类型匹配。并且应用程序的边界通常在链接时指定。整个程序包含在单个可执行文件中。应用程序运行时无法添加新模块和类型。

Objective-C 的目标是超越这些限制，使程序尽可能动态和灵活。它将大部分决策工作从构建和链接时间转移到运行时。这一理念让程序员决定发生什么，而不是被语言要求以及编译器和链接器要求人为地限制其活动。

对于面向对象设计，三种类型的动态性至关重要：

- 动态类型涉及在运行时确定对象的类。
- 动态绑定涉及在运行时确定调用哪个方法。
- 动态加载涉及在程序运行时向其添加新组件。

## Objective-C 中的多态性

多态性是不同事物对相同信号做出独特反应的能力。





每个类都有自己的命名空间这一事实导致了多态。类定义内部分配的名称与其他地方给出的名称并不冲突。这既适用于对象数据结构中的实例变量，也适用于其方法。

对象的实例变量（如同 C 结构体的字段）位于受保护的命名空间中，方法名称也是如此。与 C 函数名称不同，方法名称不是全局符号。一个类中的方法名称不能与其他类中的方法名称冲突；两个名称完全不同的类可以实现同名的方法。

对象的接口包括方法名称。当消息指示对象完成任务时，消息指定对象应使用的方法。因为多个对象可能具有同名的方法，所以消息的含义是相对于接收它的对象来理解的。当同一消息传递给两个不同的对象时，可能会触发两个不同的方法。

多态的关键优势在于它简化了编程接口。它能够建立可在类之间重用的约定。与为程序中添加的每个新函数建立新名称不同，我们可以重用现有名称。与实现它们的类分离，编程接口可以定义为一组抽象行为。

多态被定义为具有多种形式。当类层次结构通过继承连接时，通常会发生多态。

由于 Objective-C 的多态性，对成员函数的调用将根据调用函数的对象类型运行不同的代码。

考虑以下场景：我们有一个名为 Shape 的类，它为所有形状提供基本接口。形状是构建正方形和矩形的基类。

我们有函数 printArea，它将显示关于 OOP 特性多态的信息。

```
#import <Foundation/Foundation.h>

@interface Shape : NSObject {
    CGFloat area;
}

- (void)printArea;

- (void)calculateArea;
@end

@implementation Shape
- (void)printArea {
    NSLog(@"Area is %f", area);
}

- (void)calculateArea {
}

@end
```

```
@interface Square : Shape {
    CGFloat length;
}

- (id)initWithSide: (CGFloat)side;
- (void)calculateArea;
@end

@implementation Square
- (id)initWithSide: (CGFloat)side {
    length = side;
    return self;
}

- (void)calculateArea {
    area = length * length;
}

- (void)printArea {
    NSLog(@"The Area of square is %f", area);
}
@end
```

```
@interface Rectangle : Shape {
    CGFloat length;
    CGFloat breadth;
}

- (id)initWithLength: (CGFloat)rLength
andBreadth: (CGFloat)rBreadth;
@end

@implementation Rectangle
- (id)initWithLength: (CGFloat)rLength
andBreadth: (CGFloat)rBreadth {
    length = rLength;
    breadth = rBreadth;
    return self;
}

- (void)calculateArea {
    area = length * breadth;
}
@end
```

```
int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Shape *square = [[Square alloc] initWithSide:20.0];
    [square calculateArea];
    [square printArea];
    Shape *rect = [[Rectangle alloc] initWithLength:20.0 andBreadth:15.0];
    [rect calculateArea];
    [rect printArea];
    [pool drain];
    return 0;
}
```

在上面的示例中，根据 calculateArea 和 printArea 方法的可用性，要么执行基类中的方法，要么执行派生类中的方法。多态根据方法实现管理基类和派生类之间的方法切换。

## Objective-C 中的数据封装

我们必须能够摒弃实现细节，并以在标准接口下组织这些元素的单元为概念，才能在任何抽象级别上成功设计。编程单元要真正有效，接口与实现之间的屏障必须是绝对的。实现必须被封装在接口中，对程序的其他部分隐藏。封装保护实现免受意外后果和未经授权的访问。

C 中的函数是显式封装的；其实现对程序的其他部分不可用，并受到函数体外活动的保护。Objective-C 中的方法实现也同样被封装，但对象的实例变量更为重要。它们隐藏在对象内部，但从外部可见。信息隐藏是实例变量封装的另一个术语。

乍一看，在实例变量中隐藏信息可能会限制我们的编程灵活性。它为你提供了更大的行动余地，并使我们摆脱了可能面临的限制。如果对象实现的任何组件泄露出来并对程序的其他部分可访问或构成关注点，它就会束缚实现者和用户的手。双方都不能在事先咨询对方的情况下进行更改。

我们对为模拟用水程序构建的 Faucet 对象感兴趣，并希望在我们正在构建的另一个程序中使用它。一旦我们就对象的接口达成一致，就不必担心其他人正在对其进行工作、修复问题和寻找更好的实现方法。这些改进对我们有帮助，但它们都不会改变我们在程序中所做的事情。由于我们完全依赖接口，他们所做的任何事情都无法损坏我们的代码。对象的实现与我们的软件是隔离的。

此外，尽管开发 Faucet 对象的人可能好奇我们如何使用它，并希望确保它符合我们的要求，但他们并不关心我们如何编写代码。我们所做的任何事情都不会影响对象的实现，也不会限制我们在未来版本中进行修改的能力。实现受到保护，免受其他对象用户或我们可能做的任何事情的影响。

所有 Objective-C 程序都包含以下两个关键特性。

方法是执行操作的程序部分，它们被称为程序语句（代码）。

程序数据是受其函数影响的关于程序的信息。

封装是面向对象编程的一个概念，它将数据与处理数据的函数连接起来，使其免受外部影响和滥用。数据隐藏这一关键 OOP 概念最初是从数据封装发展而来的。

数据封装和数据抽象是将数据及其函数捆绑在一起的两种机制。数据封装仅公开接口，同时向用户隐藏实现细节。

通过构建用户定义的类型或类，Objective-C 实现了封装和数据隐藏的属性。例如，

```
@interface Adder : NSObject {
    NSInteger total;
}

- (id)initWithInitialNumber: (NSInteger)initialNumber;
- (void)addNumber: (NSInteger)newNumber;
- (NSInteger)getTotal;

@end
```

total 是一个私有变量，我们无法从类外部访问它。这意味着它只能由其他 Adder 类成员访问，而不能由程序的其他部分访问。这是封装的一种方法。

接口文件中的方法具有公共作用域且可访问。

## 数据封装示例

在任何实现具有公共和私有成员变量的类的 Objective-C 程序中，都可以看到数据封装和数据抽象。考虑以下情况：

```
#import <Foundation/Foundation.h>

@interface Adder : NSObject {
    NSInteger total;
}

- (id)initWithInitialNumber: (NSInteger)initialNumber;
- (void)addNumber: (NSInteger)newNumber;
- (NSInteger)getTotal;

@end
```

```
@implementation Adder
- (id)initWithInitialNumber: (NSInteger)initialNumber {
    total = initialNumber;
    return self;
}

- (void)addNumber: (NSInteger)newNumber {
    total = total + newNumber;
}

- (NSInteger)getTotal {
    return total;
}

@end

int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Adder * adder = [[Adder alloc] initWithInitialNumber:10];
    [adder addNumber:5];
    [adder addNumber:4];

    NSLog(@"Total is %d", [adder getTotal]);
    [pool drain];

    return 0;
}
```

上面的类返回数字的总和。公共成员 addNumber 和 getTotal 是类的外部接口，用户必须熟悉它们才能使用它们。私有成员 total 对外部世界隐藏，但对于类正确运行是必需的。

## 制定策略

大多数人都认识到，除非有充分理由，否则应默认将类成员设为私有。这是一种出色的封装。

数据封装至关重要，因为它是包括 Objective-C 在内的所有面向对象编程（OOP）语言的关键方面之一。

## Objective-C 中的类别

我们可能希望通过仅在特定情况下有用的行为来扩展现有类。Objective-C 提供了类别和扩展，用于向现有类添加此类扩展。




向现有类添加方法的最简单方式，也许是为了添加功能使你的应用程序中某些事情更容易完成，就是使用分类。

Objective-C 中的 @interface 关键字用于声明分类，就像在标准 Objective-C 类描述中一样，但它不表示任何来自子类的继承。相反，它使用括号来指定分类名称，例如：

```
@interface Class_Name (Category_Name)

@end
```

## 分类特征

即使我们没有原始实现源代码，也可以为 Objective-C 中的任何类建立分类。

在 Objective-C 分类中声明的任何方法都可用于原始类的所有实例及其任何子类。

在运行时，分类添加的方法与由原始类实现的方法没有区别。

让我们看一个分类实现的示例。让我们为 Cocoa 类 NSString 添加一个分类。这个分类将允许我们添加一个名为 getCopyRightString 的新方法来返回版权字符串。如下所示。

```
#import <Foundation/Foundation.h>

@interface NSString (MyAdditions)
+ (NSString *)getCopyRightString;
@end

@implementation NSString (MyAdditions)

+ (NSString *)getCopyRightString {
    return @"Copyright Point.com 2022";
}

@end
```

```
int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
    alloc] init];
    NSString *copyrightString = [NSString
    getCopyRightString];
    NSLog(@"Accessing Category: %@", copyrightString);

    [pool drain];
    return 0;
}
```

尽管分类引入的任何方法都可用于所有类实例和子类，但我们必须在任何想要使用新方法的源代码文件中导入分类头文件。否则，您可能会遇到编译器警告和失败。

因为我们的示例中只有一个类，所以没有包含任何头文件；在这种情况下，我们需要包含上述提到的头文件。

## Objective-C 中的假冒

在讨论 Objective-C 中的假冒之前，需要注意的是，假冒在 Mac OS X 10.5 中已被声明为弃用，不再可用。因此，那些不关心弃用方法的人可以跳过本章。

Objective-C 中的一个类可以完全替换程序中的另一个类。据说替换类“伪装为”目标类。相反，在允许假冒的版本中，假冒类会接收发送到目标类的所有消息。

如上所示，NSObject 中的 poseAsClass 方法允许我们替换现有类。

## 假冒限制

- 只使用一个类的直接或间接超类。
- 假冒类中未定义目标类中不存在的新实例变量（尽管它可以定义或重写方法）。
- 在假冒之前，目标类可能未接收过任何消息。
- 假冒类可以使用 super 调用重写的方法，集成目标类的实现。
- Objective-C 中的假冒类可以重写在分类中定义的方法。

```
#import <Foundation/Foundation.h>

@interface MyString : NSString

@end

@implementation MyString

- (NSString *)stringByReplacingOccurrencesOfString:(NSString *)target
                      withString:(NSString *)replacement {
    NSLog(@"Target string: %@",target);
    NSLog(@"Replacement string: %@",replacement);
}

@end

int main() {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
                                 alloc] init];
    [MyString poseAsClass:[NSString class]];
    NSString *string = @"Test";
    [string stringByReplacingOccurrencesOfString:@"a"
                                 withString:@"c"];

    [pool drain];
    return 0;
}
```

## Objective-C 中的扩展

Objective-C 中的类扩展类似于分类，但只能应用于编译时可用源代码的类（该类同时编译）。

我们不能在框架类（例如 Cocoa 或 Cocoa Touch 类如 NSString）上声明类扩展，因为类扩展声明的方法是在原始类的实现块中实现的。

扩展只是没有名称的分类。它也被称为“匿名分类”。

@interface 关键字用于声明扩展，与常规 Objective-C 类描述中的用法完全相同，但它不显示任何来自子类的继承。相反，如下所示，它只是添加括号。

```
@interface ClassName ()

@end
```

## 扩展特征

- 扩展仅为我们知道原始源代码实现的类声明。
- 类扩展仅添加该类可用的私有方法和变量。
- 即使是继承类也无法访问扩展内部声明的任何方法或变量。

## 扩展示例

让我们创建一个名为 Sample_Class 的带扩展的类。让我们在扩展中有一个名为 internalID 的私有变量。

然后，处理 internalID 之后，创建一个名为 getExternalID 的方法来返回 externalID。

以下示例无法在在线编译器中工作。

```
#import <Foundation/Foundation.h>
@interface Sample_Class : NSObject {
    NSString *name;
}
- (void)setInternalID;
- (NSString *)getExternalID;
@end
@interface Sample_Class() {
    NSString *internalID;
}
@end
```

```
@implementation Sample_Class

- (void)setInternalID {
    internalID = [NSString stringWithFormat:
    @"UNIQUEINTERNALKEY%@UNIQUEINTERNALKEY",arc4random()%100];
}

- (NSString *)getExternalID {
    return [internalID
    stringByReplacingOccurrencesOfString:
    @"UNIQUEINTERNALKEY" withString:@""] ;
}

@end

int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
    alloc] init];
    Sample_Class *sample_Class = [[Sample_Class alloc]
    init];
    [sample_Class setInternalID];
    NSLog(@"ExternalID: %@",[sample_Class
    getExternalID]);
    [pool drain];
    return 0;
}
```

在前面的情况中，internalID 未被显式返回。我们删除 UNIQUEINTERNALKEY，并简单地将剩余值提供给 getExternalID 函数。

上面的示例仅使用字符串操作，但可能包括许多功能，例如加密和解密。

## Objective-C 中的协议

Objective-C 允许我们设计协议，以指定特定上下文中使用的技术。协议在符合协议的类中实现。

例如，一个网络 URL 处理类将有一个协议，包含诸如 processCompleted 委托方法等方法，该方法在网络 URL 获取操作完成后通知调用者类。

协议语法如下所示。

```
@protocol ProtocolName
@required
// list of the required methods
@optional
// list of the optional methods
@end
```

带有 @required 关键字的方法在遵循协议的类中实现，而带有 @optional 关键字的方法是可选的。

语法如下：

```
@interface MyClass : NSObject <MyProtocol>
....
@end
```

这意味着 MyClass 的任何实例不仅会响应接口中直接声明的方法，还会响应 MyProtocol 中所需的方法。无需在类接口中重新声明协议方法；只需实现协议即可。

如果要让类使用多个协议，请将它们描述为逗号分隔的列表。我们有一个委托对象，保留对实现协议的调用对象的引用。

示例如下所示。

```
#import <Foundation/Foundation.h>

@protocol PrintProtocolDelegate
- (void)processCompleted;

@end

@interface PrintClass :NSObject {
    id delegate;
}

- (void) printDetails;
- (void) setDelegate:(id)newDelegate;
@end
```

```
@implementation PrintClass
- (void)printDetails {
    NSLog(@"Printing Details");
    [delegate processCompleted];
}

- (void) setDelegate:(id)newDelegate {
    delegate = newDelegate;
}

@end
```

```
@interface Sample_Class:NSObject<PrintProtocolDelegate>
- (void)startAction;
@end
```

```
@implementation Sample_Class
- (void)startAction {
    PrintClass *printClass = [[PrintClass alloc]init];
    [printClass setDelegate:self];
    [printClass printDetails];
}

- (void)processCompleted {
    NSLog(@"The Printing Process Completed");
}

@end
```

```
int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Sample_Class *sampleClass = [[Sample_Class alloc] init];
    [sampleClass startAction];
    [pool drain];
    return 0;
}
```



我们在前面的示例中看到了委托方法是如何被调用和执行的。它以 startAction 开始，在进程完成后，委托方法 processCompleted 被调用以通知操作已完成。

在任何 iOS 或 Mac 应用中，我们绝不会开发没有委托的程序。因此，我们必须了解委托的使用方式。为了尽量减少内存泄漏，委托对象应使用 unsafe_unretained 属性类型。

## Objective-C 中的动态绑定

动态绑定在运行时而非编译时决定调用哪个方法。后期绑定是动态绑定的另一个术语。Objective-C 中的所有方法都在运行时动态解析。选择器和接收对象共同决定运行的具体代码。

多态性通过动态绑定实现。考虑以下对象集合：Rectangle 和 Square。printArea 方法针对每个对象有不同的实现。

以下代码片段中，表达式 [anObject printArea] 应执行的具体代码在运行时决定。运行时系统使用要运行的方法的选择器，在 anObject 最终所属的任何类中查找合适的方法。

让我们看看一些演示动态绑定的基本代码。

```
#import <Foundation/Foundation.h>

@interface Square:NSObject {
    float area;
}

- (void)calculateAreaOfSide: (CGFloat)side;
- (void)printArea;
@end

@implementation Square
- (void)calculateAreaOfSide: (CGFloat)side {
    area = side * side;
}

- (void)printArea {
    NSLog(@"The Area of square is %f",area);
}
```

## 

```
@end

@interface Rectangle:NSObject {
    float area;
}

- (void)calculateAreaOfLength: (CGFloat)length
andBreadth: (CGFloat)breadth;
- (void)printArea;
@end
```

```
@implementation Rectangle

- (void)calculateAreaOfLength: (CGFloat)length
andBreadth: (CGFloat)breadth {
    area = length * breadth;
}

- (void)printArea {
    NSLog(@"The Area of Rectangle is %f",area);
}

@end
```

```
int main() {
    Square *square = [[Square alloc] init];
    [square calculateAreaOfSide:20.0];

    Rectangle *rectangle = [[Rectangle alloc] init];
    [rectangle calculateAreaOfLength:20.0
    andBreadth:15.0];

    NSArray *shapes = [[NSArray alloc] initWithObjects:
    square, rectangle, nil];
    id obj1 = [shapes objectAtIndex:0];
    [obj1 printArea];

    id obj2 = [shapes objectAtIndex:1];
    [obj2 printArea];

    return 0;
}
```

如上例所示，printArea 方法在运行时动态确定。这是动态绑定的一个示例，在涉及相似类型对象的各种情况下可能很有用。

## Objective-C 中的组合对象

我们可以在类簇中构建一个子类，该子类创建一个包含对象的类。这些组合项是类对象。因此，我们可能想知道类簇包含什么。首先，让我们定义一个类簇。

### 类簇

Foundation 框架大量使用类簇作为一种设计模式。一组私有具体子类被归类在类簇的公共抽象超类下。这一类集简化了面向对象框架的公开可见设计，而不会降低其功能丰富性。Objective-C 中的抽象工厂设计模式用于创建类簇。

与其为可比任务开发许多类，不如构建一个单一类，根据输入值处理一切。例如，在 NSNumber 中，有 char、int、bool 等多个类簇。我们将它们全部合并到一个类中，在一个地方处理所有相关操作。NSNumber 将这些基本类型的值封装为对象。

### 什么是组合对象？

我们通过在自行设计的对象中嵌入一个私有类簇对象来构建组合对象。Objective-C 中的这个组合对象可以依赖类簇对象提供基本功能，并拦截其希望以特定方式处理的消息。这种方法减少了我们必须构建的代码量，并允许我们使用 Foundation 框架经过验证的功能。

![](img/71198cb7d44aaff73322e67f971b537e_121_0.png)

组合对象。

Objective-C 中的组合对象必须声明自身为类簇抽象超类的子类。它作为子类必须重写超类的原始方法。它也可以重写派生方法，但这不是必须的，因为在 Objective-C 中，派生方法是通过原始方法实现的。

NSArray 类的 count 方法是一个示例；由中介对象重写的方法的实现可能像下面这样简单：

```
- (unsigned)count {
    return [embedded_Object count];
}
```

### 组合对象示例

请参见下面提供的 Apple 文档中的示例，以查看一个全面的示例。

```
#import <Foundation/Foundation.h>

@interface ValidatingArray : NSMutableArray {
    NSMutableArray *embeddedArray;
}

+ validatingArray;
- init;
- (unsigned)count;
- objectAtIndex: (unsigned) index;
- (void)addObject:object;
- (void) replaceObjectAtIndex: (unsigned) index
withObject:object;
- (void) removeLastObject;
- (void) insertObject:object atIndex: (unsigned) index;
- (void) removeObjectAtIndex: (unsigned) index;
@end

@implementation ValidatingArray
- init {
    self = [super init];
    if (self) {
        embeddedArray = [NSMutableArray
        allocWithZone: [self zone]] init;
    }
```

```
return self;
}
+ validatingArray {
    return [[self alloc] init];
}
- (unsigned)count {
    return [embeddedArray count];
}
- objectAtIndex:(unsigned)index {
    return [embeddedArray objectAtIndex:index];
}
- (void)addObject:(id)object {
    if (object != nil) {
        [embeddedArray addObject:object];
    }
}
- (void)replaceObjectAtIndex:(unsigned)index
withObject:(id)object {
    if (index < [embeddedArray count] && object != nil)
    {
        [embeddedArray replaceObjectAtIndex:index
            withObject:object];
    }
}
- (void)removeLastObject {
    if ([embeddedArray count] > 0) {
        [embeddedArray removeLastObject];
    }
}
- (void)insertObject:(id)object atIndex:(unsigned)
index {
    if (object != nil) {
        [embeddedArray insertObject:object
            atIndex:index];
    }
}
```

```
- (void)removeObjectAtIndex: (unsigned)index {
    if (index < [embeddedArray count]) {
        [embeddedArray removeObjectAtIndex:index];
    }
}
@end
```

```
int main() {
    NSAutoreleasePool * pool = [[NSAutoreleasePool
    alloc] init];
    ValidatingArray *validatingArray = [ValidatingArray
    validatingArray];
    [validatingArray addObject:@"Object1"];
    [validatingArray addObject:@"Object2"];
    [validatingArray addObject:[NSNull null]];
    [validatingArray removeObjectAtIndex:2];
    NSString *aString = [validatingArray
    objectAtIndex:1];
    NSLog(@"Value at the Index 1 is %@",aString);
    [pool drain];
    return 0;
}
```

在上述示例中，在典型情况下，向验证数组添加 null 对象会导致崩溃。然而，我们的验证数组可以处理它。同样，验证数组中的每个方法在标准操作序列之外还添加了验证过程。

## Objective-C 中的 Foundation 框架

Foundation 框架的具体内容可在 Apple 文档中找到，如下所示。

Foundation 框架定义了 Objective-C 类的基础层。它包括各种范式，用于指定 Objective-C 语言未涵盖的功能，并提供一组有用的基本对象类型。Foundation 框架实现以下目标。

- 提供一组精简的基本实用程序类。
- 为诸如释放等事项引入标准协议，以使软件开发更加简单。




- Unicode 字符串、对象持久化和对象传播均受支持。
- 为提高可移植性，提供一定的操作系统独立性。

该框架由 NeXTStep 创建，后被 Apple 收购，基础类包含在 Mac OS X 和 iOS 中。由于 NeXTStep 创建了它，因此它带有类前缀“NS”。

我们所有的示例应用程序都使用了 Foundation Framework。Foundation Framework 几乎是必需的。

要导入 Objective-C 类，我们通常使用 #import <Foundation/NSString.h>，但全部在 #import <Foundation/Foundation.h> 中完成，以防止导入过多类。

所有对象（包括基础工具包类）都基于 NSObject。它包含内存管理技术。它还具有一个基本运行时系统接口，并能够像 Objective-C 对象一样工作。它是所有类的根，没有基类。

## 按功能分类的基础类

| 序号 | 类型和描述 |
| --- | --- |
| 1 | 数据存储。NSArray、NSDictionary 和 NSSet 为任何类型的 Objective-C 对象提供存储。 |
| 2 | 文本和字符串。NSString 类表示由 NSString 和 NSString 类使用的多个字符组。文本字符串由 NSString 类表示，包括查找、组合和比较文本的方法。NSScanner 对象从 NSString 对象扫描数字和单词。 |
| 3 | 日期和时间。NSDate、NSTimeZone 和 NSCalendar 类保存和表示日期和时间信息。它们提供确定日期和时间变化的方法。它们提供以多种格式显示日期和时间的方法，并根据全球位置（与 NSLocale 协作）更改日期和时间。 |
| 4 | 异常处理。异常处理用于处理不可预见的情况，并且可通过 NSException 在 Objective-C 中使用。 |
| 5 | 文件处理。类 NSFileManager 用于管理文件。 |
| 6 | URL 加载系统。一组类和协议允许用户访问标准 Internet 协议。 |

## Objective-C 中的快速枚举

快速枚举是 Objective-C 的一项功能，有助于遍历集合。因此，要理解快速枚举，我们必须先了解下一部分中涵盖的集合。

## Objective-C 中的集合

集合是基本构造。其功能是保存和处理其他项目。集合的根本目标是提供一种标准机制，以有效地存储和检索事物。

集合有几种类型。虽然它们都提供相同的功能，即能够包含其他项目，但它们主要在对象检索方式上有所不同。Objective-C 中最常用的集合有：

- NSArray
- NSSet
- NSMutableSet
- NSDictionary
- NSMutableDictionary
- NSMutableArray

快速枚举的语法

```
for (class_Type variable in collection_Object) {
    statements
}
```

快速枚举示例如下

```objective-c
#import <Foundation/Foundation.h>

int main() {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSArray *array = [[NSArray alloc] initWithObjects:@"string1",
    @"string2", @"string3", nil];

    for (NSString *aString in array) {
        NSLog(@"The Value is: %@", aString);
    }
    [pool drain];
    return 0;
}
```

## 反向快速枚举

```
for (class_Type variable in [collection_Object reverseObjectEnumerator]) {
    statements
}
```

在快速枚举中，reverseObjectEnumerator 的示例如下。

```objective-c
#import <Foundation/Foundation.h>

int main() {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSArray *array = [NSArray alloc] initWithObjects:@[@"string1",
    @"string2", @"string3", nil];
    for (NSString *aString in [array reverseObjectEnumerator]) {
        NSLog(@"The Value is: %@", aString);
    }
    [pool drain];
    return 0;
}
```

## Objective-C 中的内存管理

内存管理是每种编程语言中必要的过程。它是对象在需要时分配内存、在不再需要时释放内存的过程。

对象内存管理是一个性能问题；如果应用程序不释放未使用的对象，其内存占用会扩大，性能会下降。

Objective-C 的内存管理方法可分为两类。

- “手动保留-释放”或 MRR
- “自动引用计数”或 ARC

## “手动保留-释放”或 MRR

在 MRR 中，我们通过独立跟踪项目来显式管理内存。这是通过使用一种称为引用计数的模型来实现的，该模型由基础类 NSObject 与运行时环境结合提供。

Objective-C 中 MRR 和 ARC 的唯一区别在于，前者由我们手动处理保留和释放，而后者由系统自动处理。

下图展示了 Objective-C 中内存管理工作原理的示例。

![](img/71198cb7d44aaff73322e67f971b537e_128_0.png)

手动保留-释放。

上图显示了类 A 对象的内存生命周期。如您所见，Objective-C 中的保留计数显示在对象下方；当保留计数达到 0 时，该项被释放，其内存将重新分配给其他对象使用。

NSObject 中的 alloc/init 函数用于构建类 A 对象。当前保留数为 1。

类 B 现在持有类 A 的对象，类 A 对象的保留计数现在为 2。

然后由类 C 复制该项。它现在被构建为类 A 的新实例，具有相同的实例变量。保留计数为 1，而不是原始对象的保留计数。图中的虚线表示此情况。

类 C 使用 release 方法释放复制的对象，导致保留计数降至 0，该项被销毁。

原始类 A 对象的保留计数为 2，在销毁前必须释放两次。这是通过类 A 和类 B 的 release 语句分别将保留计数设置为 1 和 0 来完成的。该对象最终被销毁。

## 基本 MRR 规则

- 我们拥有所创建的一切：以“alloc”、“new”、“copy”或“mutableCopy”开头的方法用于构建对象。
- 我们可以使用 retain 来获取对象的所有权：接收到的对象通常保证在接收它的方法内保持有效。该方法也可以安全地将对象返回给其调用者。retain 在两种场景下使用。
- 我们使用访问器方法或 init 方法来获取我们希望作为属性值保存的对象的所有权。
- 为避免因另一操作导致对象失效。
- 当我们不再需要某物时，必须放弃其所有权：使用 release 消息或 autorelease 消息来放弃对项目的控制。因此，在 Cocoa 术语中，放弃对象的所有权被称为“释放”对象。
- 我们不得放弃不拥有的东西的所有权：这是前述政策规范的结果。

```objective-c
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void) sampleMethod;
@end
```

```objective-c
@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, Everyone \\n");
}

- (void)dealloc {
    NSLog(@"Object deallocated");
    [super dealloc];
}

@end

int main() {
    /* my first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass sampleMethod];

    NSLog(@"Retain Count after the initial allocation: %d",
    [sampleClass retainCount]);
    [sampleClass retain];

    NSLog(@"Retain Count after the retain: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"Retain Count after the release: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"SampleClass dealloc will call before this");

    // Should set object to nil
    sampleClass = nil;
    return 0;
}
```

## “自动引用计数”或 ARC

自动引用计数（ARC）采用与 MRR 相同的引用计数方法，但它会在构建时为我们插入适当的内存管理方法调用。对于新项目，我们强烈建议采用 ARC。如果我们使用 ARC，通常不需要知道本章详细介绍的底层实现，而



在某些情况下可能会有所帮助。有关 ARC 的更多信息，请参阅 Transitioning to ARC 发行说明。

在 ARC 中，我们无需引入 release 和 retain 方法，因为编译器会自行处理。Objective-C 核心 C 的方法论未发生变化。在内部，它简化了开发者的编写工作，无需担心 retain 和 release 操作，从而减少编写的代码量和内存泄漏的风险。

另一种称为垃圾回收（garbage collection）的概念在 Mac OS X 中与 MRR 一起使用，但自 OS X Mountain Lion 中弃用以来已不再被采用。此外，垃圾回收从未适用于 iOS 对象。在使用 ARC 时，OS X 上也不使用垃圾回收。

以下是 ARC 的一个示例。由于在线编译器不支持 ARC，此代码将无法运行。

```
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void)sampleMethod;
@end

@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, everyone \n");
}

- (void)dealloc {
    NSLog(@"Object deallocated");
}

@end

int main() {
    /* my first program in the Objective-C */
    @autoreleasepool {
        SampleClass *sampleClass = [[SampleClass alloc] init];
        [sampleClass sampleMethod];
        sampleClass = nil;
    }
    return 0;
}
```

本章介绍了 OOP 的概念及其相关示例。

## 参考文献

- 1. 使用 Objective-C 进行面向对象编程。
- 2. Obj-C 内存管理。
- 3. Objective-C 环境设置 – https://www.tutorialspoint.com/objective_c/objective_c_environment_setup.htm#:~:text=In%20order%20to%20run%20Objective_c_install%20the%20GNUstep%20Core%20Package, 访问于 2022 年 5 月 6 日。
- 4. 安装 Objective-C 编译器 – http://referencedesigner.com/tutorials/objective_c/02.php, 访问于 2022 年 5 月 6 日。
- 5. 在 Windows 上安装和使用 GNUstep 和 Objective-C – https://www.techtopia.com/index.php/Installing_and_using_GNUstep_and_Objective-C_on_Windows, 访问于 2022 年 5 月 6 日。
- 6. Objective-C 程序结构 – https://www.tutorialspoint.com/objective_c/objective_c_program_structure.htm, 访问于 2022 年 5 月 7 日。
- 7. Objective-C 中的结构体 – https://www.educative.io/answers/what-are-structures-in-objective-c, 访问于 2022 年 5 月 7 日。
- 8. Objective-C 代码 – https://developer.apple.com/library/archive/referenceLibrary/GettingStarted/RoadMapiOS-Legacy/chapters/WriteObjective-CCode/WriteObjective-CCode.html, 访问于 2022 年 5 月 7 日。
- 9. 在 Mac OS X 上安装 Xcode 和编译 Objective-C – https://www.techtopia.com/index.php/Installing_Xcode_on_Mac_OS_X_Compiling_Objective-C_on_Mac_OS_X#Installing_Xcode_on_Mac_OS_X, 访问于 2022 年 5 月 7 日。
- 10. 类是对象的蓝图 – https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/DefiningClasses/DefiningClasses.html#:~:text=Working%20with%20Objects.,ObjectiveC%20DC%20Classes%20are%20also%20Objects,but%20they%20can%20receive%20messages, 访问于 2022 年 5 月 7 日。
- 11. Objective-C 类与对象 – https://www.tutorialspoint.com/objective_c/objective_c_classes_objects.htm, 访问于 2022 年 5 月 9 日。
- 12. 快速复习：什么是 Objective-C – https://blog.teamtreehouse.com/beginners-guide-objective-c-classes-objects, 访问于 2022 年 5 月 9 日。
- 13. Objective-C 中的类、对象和方法 – https://www.informit.com/articles/article.aspx?p=1722550&seqNum=7, 访问于 2022 年 5 月 9 日。
- 14. Objective-C 实例 – http://www.apeth.com/iOSBook/ch05.html, 访问于 2022 年 5 月 9 日。

# 接口和 API

## 本章内容

- 接口
- API

在上一章中，我们讨论了 Objective-C 中的 OOP 概念，在本章中，我们将介绍接口和 API。

## Objective-C 中的 iOS

Objective-C 是 iOS 开发中使用的编程语言。它是一种面向对象的语言。因此，有面向对象编程语言经验的人会觉得它很简单。

## 实现和接口

在 Objective-C 中，声明类的文件称为接口文件，定义类的文件称为实现文件。

基本的接口文件 MyExample.h 可能如下所示：

```
@interface MyClass:NSObject {
    // class-variable declared
}

// class-properties declared
// class-methods and instance-methods declared
@end
```

实现文件 MyExample.m 可能如下所示：

```
@implementation MyClass
// class-methods defined
@end
```

## 对象创建

对象的创建方式如下：

```
MyExample *objectName = [[MyClass alloc] init];
```

## 方法

Objective-C 中声明的以下方法：

```
- (returnType) method_Name: (type_Name) variable1 :(type_Name) variable2;
```

## 示例：

```
- (void) calculateAreaForRectangleWithLength: (CGFloat) length
andBreadth: (CGFloat) breadth;
```

我们可能会好奇 andBreadth 字符串的用途；它是一个可选字符串，帮助我们更轻松地阅读和理解方法，尤其是在调用时。我们在同一个类中使用以下行来调用此函数：

```
[self calculateAreaForRectangleWithLength:40
andBreadth:30];
```

如前所述，andBreadth 的用法有助于我们理解 breadth 是 20。self 用于指示该方法是类方法。

## 类方法

无需先构建类对象即可访问类方法。它们不与任何变量或对象关联。示例如下所示。

```
+ (void) simpleClass_Method;
```

通过使用类名（假设为 MyExample）来访问，如下所示：

```
[MyExample simpleClass_Method];
```

## 实例方法

仅在创建类对象后才能访问实例方法。为实例变量预留内存。以下是实例方法的示例。

```
- (void)simpleInstance_Method;
```

创建类对象后，可以按如下方式访问：

```
MyExample *objectName = [[MyExample alloc] init];
[object_Name simpleInstance_Method];
```

## 重要的 Objective-C 数据类型

| 序号 | 数据类型 |
|---|---|
| 1 | NSString<br>它是字符串表示。 |
| 2 | CGFloat<br>它表示浮点值（也允许普通 float，但更推荐使用 CGFloat）。 |
| 3 | NSInteger<br>它用于表示整数。 |
| 4 | BOOL<br>它用于表示布尔操作（YES 或 NO 是允许的 BOOL 类型）。 |

## 打印日志

NSLog – 此函数用于打印语句。在发布和调试模式下，它们将分别显示在设备日志和调试控制台中。示例：

```
NSLog(@"^");
```

## 控制结构

除了少数修改（例如 for-in 语句）之外，大多数控制结构与 C 和 C++ 相同。

## 属性

变量属性用于允许外部类访问该类。
示例，

```
@property(nonatomic, strong) NSString *myString;
```

## 属性访问

要访问属性，请使用点运算符。我们将按如下方式访问前面提到的属性。

```
self.myString = @"Test";
```

我们也可以使用以下所示的 set 方法。

```
[self setMyString:@"Test"];
```

## 分类

分类用于为现有类添加新方法。我们可以向甚至没有定义实际类的实现文件的类添加方法。以下是我们类的分类示例：

```
@interface MyExample(customAdditions)
- (void)sampleCategoryMethod;
@end
```

```
@implementation MyExample(categoryAdditions)
- (void)sampleCategoryMethod {
    NSLog(@"Just test category");
}
```

## 数组

Objective-C 中使用的数组类是 NSMutableArray 和 NSArray。名称暗示前者是可变的，而后者是不可变的。示例如下所示。

```
NSMutableArray *bMutableArray = [[NSMutableArray alloc] init];
[anArray addObject:@"firstObject"];
NSArray *bImmutableArray = [[NSArray alloc] initWithObjects:@"firstObject", nil];
```



## Dictionary

Objective-C 中使用的字典类为 NSMutableDictionary 和 NSDictionary。名称暗示前者是可变的，而后者是不可变的。示例如下。

```
NSMutableDictionary *bMutableDictionary =
    [[NSMutableDictionary alloc] init];
    [bMutableDictionary setObject:@"firstObject"
    forKey:@"aKey"];
   NSDictionary *bImmutableDictionary = [NSDictionary
   alloc] initWithObjects: [NSArray
   arrayWithObjects:@"firstObject", nil] forKeys: [NSArray
   arrayWithObjects:@"bKey", nil]];
```

## Environment Setup

这里我们将讨论环境设置。

### Installation of Xcode

- 步骤 1：从以下网址下载最新版本的 Xcode：https://developer.apple.com/downloads/。

![](img/71198cb7d44aaff73322e67f971b537e_137_0.png)

- 步骤 2：双击打开 Xcode dmg 文件。
- 步骤 3：我们将发现一个已安装并打开的设备。
- 步骤 4：窗口将显示两个项目：Xcode 程序和应用程序文件夹的快捷方式。
- 步骤 5：将 Xcode 拖到应用程序文件夹以将其复制到我们的应用中。
- 步骤 6：Xcode 现在将作为其他应用的一部分可用，我们可以选择并执行它。

## Interface Builder

界面构建器是一种允许快速构建 UI 界面的工具。我们拥有一系列为使用而设计的 UI 组件。我们只需将其拖放到 UI 视图中。在接下来的页面中，我们将学习添加 UI 元素、生成出口（outlets）以及为 UI 元素创建动作。

右下角的对象库包含所有基本 UI 元素。文件扩展名 xibs 常用于指代用户界面。每个 xib 都与一个视图控制器相关联。

## Simulator for iOS

iOS 模拟器包含两种设备：各种版本的 iPhone 和 iPad。iPhone 型号包括 iPhone（标准版）、iPhone Retina 和 iPhone 5。iPad 有两种类型：iPad 和 iPad Retina。

我们可以在 iOS 模拟器中复制位置，以试验应用的纬度和经度效果。在模拟器中，我们还可以模拟内存警告和通话状态。模拟器可用于大多数目的，尽管它无法测试加速度计等设备功能。因此，我们可能始终需要一台 iOS 设备来彻底测试所有应用场景。

## First iPhone Application

开发第一个应用：
我们将制作一个简单的单视图应用（空白 App）以在 iOS 模拟器上运行。
步骤如下。

- 步骤 1：启动 Xcode 并选择创建一个新的 Xcode 项目。
- 步骤 2：单击 Single View Application。
- 步骤 3：输入产品名称、应用名称、组织名称，最后是公司标识。
- 步骤 4：确保启用了 Use Automatic Reference Counting，以便在不再需要时自动释放分配的资源。接下来，单击。
- 步骤 5：选择项目目录并单击 Create。
- 步骤 6：我们将能够在支持的方向和构建与发布选项之间进行选择。有一个部署目标字段：我们想要支持的设备版本；假设我们选择 4.3，即当前允许的最小部署目标。这些不是必需的，我们暂时可以专注于执行程序。
- 步骤 7：现在，从运行按钮旁边的下拉菜单中选择 iPhone 模拟器并按下运行按钮。
- 步骤 8：我们现在已成功运行第一个应用程序。

让我们修改背景颜色以开始使用界面构建器。选择 ViewController.xib。更改右侧的背景颜色并运行。

部署目标默认配置为 iOS 6.0，并启用了自动布局。在构建此应用程序的开始时，我们调整了部署目标，以确保其在 iOS 4.3 及更高版本的设备上运行，但我们确实禁用了自动布局。

要关闭自动布局，请取消选中每个 nib（即 xib 文件）的文件检查器中的自动布局复选框。Xcode 项目 IDE 的各个部分列于下文。

文件检查器位于检查器选择栏中，可以在那里取消选中自动布局。当我们想要面向 iOS 6 设备时，可以使用自动布局。如果将部署目标提高到 iOS 6，我们还将能够使用多种新功能，例如 Passbook。目前，让我们继续将 iOS 4.3 作为部署目标。

## First iOS Application's Code

为您的应用程序创建了五个单独的文件。以下是它们的列表：

- AppDelegate.h
- AppDelegate.m
- ViewController.h
- ViewController.m
- ViewController.xib

## AppDelegate.h

```
// Header File that provides all the UI related items.
#import <UIKit/UIKit.h>

// Forward-declaration (Used when class will define /
// imported in the future)
@class ViewController;

// Interface for the Appdelegate
@interface AppDelegate : UIResponder
<UIApplicationDelegate>

// Property-window
@property (strong, nonatomic) UIWindow *window;

// Property-Viewcontroller
@property (strong, nonatomic) ViewController
*viewController;
//this marks end of the interface
@end
```

### Important code elements:

- AppDelegate 是 UIResponder 的子类，用于处理 iOS 事件。
- 实现 UIApplicationDelegate 代理方法，这些方法提供关键的应用程序事件，例如启动完成、即将终止等。
- 要管理和协调 iOS 设备屏幕上的多个视图，请使用 UIWindow 对象。它类似于所有其他视图加载其上的基础视图。一个应用程序通常只有一个窗口。
- UIViewController 处理屏幕流程。

## AppDelegate.m

```
#import "AppDelegate.h"

// Imports viewcontroller to load
#import "ViewController.h"

// Here Class definition starts
@implementation AppDelegate

// Method to intimate us that application launched
successfully.
- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)
launchOptions {
    self.window = [[UIWindow alloc]
    initWithFrame:[[UIScreen mainScreen] bounds]];

    // Override point for customization after the
    application launch.
    self.viewController = [[ViewController alloc]
    initWithNibName:@"ViewController" bundle:nil];
    self.window.rootViewController = self.viewController;
    viewController;

    [self.window makeKeyAndVisible];
    return YES;
}

- (void)applicationWillResignActive:(UIApplication *)
application {
/* Use this method to release the shared resources,
save user data,
invalidate timers, and store enough application
state information
to restore our application to its current state if
it is
terminated later. If our application supports
background
execution, this method is called instead of
applicationWillTerminate: when a user quits.*/
}

- (void)applicationWillEnterForeground:(UIApplication
*)application {
/* Called as part of transition from the background
to the
inactive state. Here we can undo many of the
changes made on
entering background.*/
}

- (void)applicationDidBecomeActive:(UIApplication *)
application {
/* Restart any tasks that were paused (or not yet
started) while
application was inactive. If the application was
previously in
background, optionally refresh user interface.*/
}

- (void)applicationWillTerminate:(UIApplication *)
application {
/* Called when application is about to terminate.
Save data if
appropriate. See also
applicationDidEnterBackground:. */
}

- (void)applicationWillTerminate:(UIApplication *)
application {
/* Called when application is about to terminate.
Save data if appropriate.
See also applicationDidEnterBackground:. */
}
@end
```

### Important code elements:

- 此处指定了 UIApplication 的代理。此处指定的方法是 UI 应用程序代理，没有用户定义的方法。
- 创建一个 UIWindow 对象来容纳程序。
- 作为窗口的第一个视图控制器，分配了 UIViewController。
- 使用 makeKeyAndVisible 函数使窗口可见。





### ViewController.h

```
#import <UIKit/UIKit.h>
// Interface for the class ViewController
@interface ViewController : UIViewController
@end
```

重要代码元素：

- ViewController 类派生自 UIViewController 类，后者为 iOS 应用提供了主要的视图管理机制。

### ViewController.m

```
#import "ViewController.h"
// Category, extension of the ViewController class
@interface ViewController ()
@end

@implementation ViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after the loading view,
    typically from nib.
}
- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}
@end
```

重要代码元素：

- 介绍性类 UIViewController 定义了此处使用的两个方法。
- 在 viewDidLoad 中执行初始设置，该方法在视图加载后被调用。
- 在内存警告的情况下，将调用 didReceiveMemoryWarning 方法。

## iOS 中的 Actions 和 Outlets

在 iOS 中，actions 和 outlets 分别称为 ibActions 和 ibOutlets，其中 ib 代表 interface builder。这些是 UI 组件，在我们直观了解如何应用它们后，将对它们进行探究。

### Actions 和 Outlets – 涉及的步骤：

- Step 1: 让我们使用我们的第一个 iPhone 应用程序。
- Step 2: 从导航部分选择 ViewController.xib 文件。
- Step 3: 我们现在可以从窗口右侧的库面板中选择 UI 组件。
- Step 4: 在我们的界面构建器中，将 UI 元素拖放到我们的显示区域。
- Step 5: 在我们的视图中插入一个 Label 和一个 Round Rect Button。
- Step 6: 单击工作区工具栏（位于右上角）中的 Editor Selector 按钮。选择 Assistant editor 按钮。
- Step 7: 在编辑器区域中央，我们注意到两个窗口：ViewController.xib 和 ViewController.h。
- Step 8: 右键单击标签，选择、按住并拖动新的引用出口。
- Step 9: 将 ViewController.h 插入花括号之间的空格中。如果文件中没有花括号，请先添加 ViewController。
- Step 10: 为出口输入标签名称，在此例中为 myTitleLabel。单击 connect 时，ibOutlet 将完成。
- Step 11: 要添加一个 action，右键单击 Round rect 按钮，选择 Touch up inside，并将其拖动到花括号下方。
- Step 12: 释放它并将其命名为 setTitleLabel。
- Step 13: 打开 ViewController.m 文件并查找下面描述的函数。

```
- (IBAction) setTitleLabel:(id) sender {
}
```

- Step 14: 在上述过程内插入以下语句。

```
[myTitleLabel setText:@"Heyyy"];
```

- Step 15: 现在，单击运行按钮启动应用程序。
- Step 16: 现在按下按钮。
- Step 17: 按钮上的 action 已更新我们建立的标签。
- Step 18: 从上面的示例中，IBOutlet 建立对 UIElement（此处为 UILabel）的引用。同样，IBAction 将 UIButton 与在 touch-up inside 事件时调用的方法关联。
- Step 19: 我们可以在创建 action 时通过选择不同的事件来进行实验。

## iOS 中的 Delegates

代理示例：

假设对象 A 请求对象 B 执行一个操作。对象 A 应该知道 B 已完成任务，并在活动结束时采取适当操作。这是在 delegates 的协助下完成的。

前面示例中的主要原则是：

- B 的 delegate 对象是 A。
- A 将是 B 的引用。
- B 的 delegate 方法将由 A 实现。
- B 将通过 delegate 技术通知 A。

### 如何创建 Delegate

- Step 1: 首先创建一个单视图应用程序。
- Step 2: 然后选择 File → New → File。
- Step 3: 选择 Objective-C Class，然后单击 Next。
- Step 4: 将类命名为 SampleProtocols，NSObject 作为子类。
- Step 5: 然后单击 Create。
- Step 6: 向 SampleProtocols.h 文件添加一个协议，更新后的代码如下：

```
#import <Foundation/Foundation.h>

// Here Protocol definition starts
@protocol SampleProtocolsDelegate <NSObject>
@required
- (void) processCompleted;
@end

// Here Protocol Definition ends
@interface SampleProtocols : NSObject {
// Delegate to respond-back
id <SampleProtocolsDelegate> _delegate;
}
@property (nonatomic, strong) id delegate;
- (void)startSampleProcess; // Instance-method
@end
```

- Step 7: 通过更改以下 SampleProtocols.m 文件将实例方法付诸实施。

```
#import "SampleProtocols.h"

@implementation SampleProtocols
- (void)startSampleProcess {
[NSTimer scheduledTimerWithTimeInterval:3.0
target:self.delegate
selector:@selector(processCompleted)
userInfo:nil repeats:NO];
}
@end
```

- Step 8: 从对象库中拖动一个 UILabel 到 ViewController.xib 中的 UIView 上。
- Step 9: 为标签创建一个 IBOutlet，将其命名为 myLabel，然后修改 ViewController.h 中的代码以使用 SampleProtocolsDelegate。

```
#import <UIKit/UIKit.h>
#import "SampleProtocols.h"

@interface ViewController : UIViewController<SampleProtocolsDelegate> {
    IBOutlet UILabel *myLabel;
}

@end
```

- Step 10: 实现 delegate 方法，创建一个 SampleProtocols 对象，并调用 startSampleProcess 方法。更新后的 ViewController.m 文件如下：

```
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    SampleProtocols *sampleProtocols =
    [[SampleProtocols alloc] init];
    sampleProtocols.delegate = self;
    [myLabel setText:@"Processing......."];
    [sampleProtocols startSampleProcess];
    // Do any additional setup after loading view,
    typically from nib.
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

#pragma mark - Sample protocols delegate
- (void)processCompleted {
    [myLabel setText:@"Process-Completed"];
}
@end
```

- Step 11: 我们将看到结果。标签最初显示“processing...”，当 SampleProtocols 对象调用 delegate 方法时会发生变化。

## UI 元素

什么是 UI 元素？
UI 元素是应用程序用户界面的可视组件。其中一些组件是交互式的，例如按钮和文本框，而另一些是指示性的，例如照片和标签。

我们如何插入 UI 元素？
我们可以使用代码和界面构建器两种方式添加 UI 组件。根据情况，可以任选其一。

### 我们的重点

在我们的应用中，我们将重点放在使用代码添加 UI 组件上。界面构建器基础且简单直接；UI 组件只需拖放即可。

### 我们的策略

我们将开发一个基本的 iOS 应用程序，并用它来演示一些 UI 功能。

- Step 1: 创建一个基于视图的应用程序，就像我们制作第一个 iOS 应用时一样。
- Step 2: 只会更新 ViewController.h 和 ViewController.m 文件。
- Step 3: 在我们的 ViewController.m 文件中，我们添加一个用于构建 UI 元素的函数。
- Step 4: 在我们的 viewDidLoad 函数中，我们将调用此方法。
- Step 5: 代码中的关键代码行已在其上方使用单行注释进行了澄清。

### UI 元素列表

下表列出了 UI 组件及其相关功能：

| 序号 | UI 特定元素 | 描述 |
|---|---|---|
| 1 | 文本字段 | 一个用户界面元素，允许程序接收用户输入。 |
| 2 | 输入类型 - 文本字段 | 使用 UITextField 的 keyboard 属性，我们可以指定用户可以提供的输入类型。 |
| 3 | 按钮 | 它负责管理用户操作。 |
| 4 | 标签 | 它用于显示静态内容。 |
| 5 | 工具栏 | 它用于根据我们当前的观点修改任何内容。 |
| 6 | 状态栏 | 它显示设备的重要信息。 |
| 7 | 导航栏 | 它具有来自导航控制器的导航按钮和一个可 push 和 pop 的视图控制器堆栈。 |
| 8 | 标签栏 | 它通常用于在同一视图内的不同子任务、视图或模型之间切换。 |
| 9 | 图像视图 | 它用于显示单个图像或一系列图像。 |
| 10 | 滚动视图 | 它用于显示大于屏幕尺寸的内容。 |
| 11 | 表格视图 | 它在众多行和部分中显示可滚动的数据列表。 |
| 12 | 分割视图 | 它用于显示两个窗格，主窗格控制详细信息窗格上的信息。 |
| 13 | 文本视图 | 它显示可滚动的文本内容列表，如有需要可进行编辑。 |
| 14 | 视图过渡 | 它描述视图之间的不同过渡。 |
| 15 | 选择器 | 它用于从列表中显示和选择数据。 |
| 16 | 开关 | 它用作活动的禁用和启用开关。 |
| 17 | 滑块 | 它允许用户在一系列可能值中对值或过程进行更改。 |
| 18 | 警告 | 它用于向用户提供关键信息。 |
| 19 | 图标 | 它是活动或与程序相关的任何事物的可视化描述。 |





## iOS 中的加速度计

加速度计检测设备在 x、y、z 三个方向上的位置变化。我们可以确定设备相对于地面的当前位置。此示例需要在实际设备上运行，在模拟器中无法正常工作。

使用加速度计涉及的步骤：

- 步骤 1：创建一个基本的基于 View 的应用程序。
- 步骤 2：在 ViewController.xib 中，添加三个标签并创建名为 xlabel、ylabel 和 zlabel 的 IBOutlet。
- 步骤 3：对 ViewController.h 进行以下更改：

```objective-c
#import <UIKit/UIKit.h>
@interface ViewController : UIViewController<UIAccelerometerDelegate> {
IBOutlet UILabel *xlabel;
IBOutlet UILabel *ylabel;
IBOutlet UILabel *zlabel;
}
@end
```

- 步骤 4：对 ViewController.m 进行以下更改：

```objective-c
#import "ViewController.h"
@interface ViewController ()
@end
@implementation ViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    [[UIAccelerometer sharedAccelerometer] setDelegate:self];
    // Do any additional setup after loading the view, typically from a nib
}
- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}
- (void)accelerometer:(UIAccelerometer *)accelerometer didAccelerate:(UIAccelerometer *)acceleration {
    [xlabel setText:[NSString stringWithFormat:@"%f", acceleration.x]];
    [ylabel setText:[NSString stringWithFormat:@"%f", acceleration.y]];
    [zlabel setText:[NSString stringWithFormat:@"%f", acceleration.z]];
}
@end
```

## iOS 中的通用应用程序

通用应用程序是针对 iPhone 和 iPad 创建的单一二进制文件。通用应用程序支持代码复用和快速升级。

通用应用程序涉及的步骤：

- 步骤 1：创建一个基本的基于 View 的应用程序。
- 步骤 2：在右侧文件检查器中，将 ViewController.xib 文件重命名为 ViewController_iPhone.xib。
- 步骤 3：选择 File → New → File...，然后在子标题“用户界面”下选择 View。接下来，单击。
- 步骤 4：将 iPad 选为设备系列，然后单击 Next。
- 步骤 5：选择 Create 并将文件保存为 ViewController_iPad.xib。
- 步骤 6：在 ViewController_iPhone.xib 和 ViewController_iPad.xib 中，在屏幕中央放置一个标签。
- 步骤 7：在 ViewController_iPad.xib 中选择身份检查器，并将自定义类更改为 ViewController。
- 步骤 8：更新应用程序：在 AppDelegate.m 中，按如下方式使用 didFinishLaunching:withOptions 函数：

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    // Override point for the customization after the application launch.
    if (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPhone) {
        self.viewController = [[ViewController alloc] initWithNibName:@"ViewController_iPhone" bundle:nil];
    } else {
        self.viewController = [[ViewController alloc] initWithNibName:@"ViewController_iPad" bundle:nil];
    }
    self.window.rootViewController = self.viewController;
    [self.window makeKeyAndVisible];
    return YES;
}
```

- 步骤 9：将项目摘要中的设备更改为通用。

## iOS 中的相机管理

相机是移动设备的典型功能。我们可以使用相机拍照并在程序中使用它们；这也相当简单。

相机管理涉及的步骤：

- 步骤 1：创建一个基本的基于 View 的应用程序。
- 步骤 2：向 ViewController.xib 添加一个按钮并为其创建 IBAction。
- 步骤 3：添加一个图像视图并创建名为 imageView 的 IBOutlet。
- 步骤 4：对 ViewController.h 进行以下更改：

```objective-c
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController<UIImagePickerControllerDelegate> {
    UIImagePickerController *imagePicker;
    IBOutlet UIImageView *imageView;
}

- (IBAction)showCamera:(id)sender;
@end
```

- 步骤 5：对 ViewController.m 进行以下更改：

```objective-c
#import "ViewController.h"

@interface ViewController ()
@end

@implementation ViewController
- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)showCamera:(id)sender {
    imagePicker.allowsEditing = YES;
    if ([UIImagePickerController isSourceTypeAvailable:UIImagePickerControllerSourceTypeCamera]) {
        imagePicker.sourceType = UIImagePickerControllerSourceTypeCamera;
    } else {
        imagePicker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary;
    }
    [self presentModalViewController:imagePicker animated:YES];
}

- (void)imagePickerController:(UIImagePickerController *)picker didFinishPickingMediaWithInfo:(NSDictionary *)info {
    UIImage *image = [info objectForKey:UIImagePickerControllerEditedImage];
    if (image == nil) {
        image = [info objectForKey:UIImagePickerControllerOriginalImage];
    }
    imageView.image = image;
}

- (void)imagePickerControllerDidCancel:(UIImagePickerController *)picker {
    [self dismissModalViewControllerAnimated:YES];
}
@end
```

## iOS 中的位置处理

如果用户允许应用程序使用 Core Location 框架访问该信息，我们可以简单地在 iOS 中找到用户的当前位置。位置处理涉及的步骤：

- 步骤 1：创建一个基本的基于 View 的应用程序。
- 步骤 2：选择我们的项目文件，然后选择目标，添加 CoreLocation 框架。
- 步骤 3：在 ViewController.xib 中，添加两个标签并创建名为 latitudeLabel 和 longitudeLabel 的 IBOutlet。
- 步骤 4：选择 File -> New -> File... -> 选择 Objective-C 类并单击下一步。
- 步骤 5：将类命名为 LocationHandler，"父类" 设为 NSObject。
- 步骤 6：单击 Create 按钮。
- 步骤 7：对 LocationHandler.h 进行以下更改：

```objective-c
#import <Foundation/Foundation.h>
#import <CoreLocation/CoreLocation.h>
@protocol LocationHandlerDelegate <NSObject>
@required
-(void)didUpdateToLocation:(CLLocation *)newLocation fromLocation:(CLLocation *)oldLocation;
@end

@interface LocationHandler : NSObject<CLLocationManagerDelegate> {
    CLLocationManager *locationManager;
}
@property(nonatomic, strong) id<LocationHandlerDelegate> delegate;
+ (id)getSharedInstance;
- (void)startUpdating;
- (void)stopUpdating;
@end
```

- 步骤 8：对 LocationHandler.m 进行以下更改：

```objective-c
#import "LocationHandler.h"
static LocationHandler *DefaultManager = nil;
@interface LocationHandler()
- (void)initiate;
@end
//implementation
@implementation LocationHandler
+ (id)getSharedInstance {
    if (!DefaultManager) {
        DefaultManager = [[self allocWithZone:NULL] init];
        [DefaultManager initiate];
    }
    return DefaultManager;
}
- (void) initiate {
    locationManager = [[CLLocationManager alloc] init];
    locationManager.delegate = self;
}
- (void)startUpdating {
    [locationManager startUpdatingLocation];
}
- (void) stopUpdating {
    [locationManager stopUpdatingLocation];
}
- (void)locationManager:(CLLocationManager *)manager didUpdateToLocation:(CLLocation *)newLocation fromLocation:(CLLocation *)oldLocation {
    if ([self.delegate respondsToSelector:@selector(didUpdateToLocation:fromLocation:)]) {
        [self.delegate didUpdateToLocation:oldLocation fromLocation:newLocation];
    }
}
@end
```

- 步骤 9：更新 ViewController.h 以包含 LocationHandler 代理和两个 IBOutlet。

```objective-c
#import <UIKit/UIKit.h>
#import "LocationHandler.h"
@interface ViewController : UIViewController<LocationHandlerDelegate> {
    IBOutlet UILabel *latitudeLabel;
    IBOutlet UILabel *longitudeLabel;
}
@end
```

- 步骤 10：对 ViewController.m 进行以下更改：

```objective-c
#import "ViewController.h"
@interface ViewController ()
@end




```objc
@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    [[LocationHandler getSharedInstance] setDelegate:self];
    [[LocationHandler getSharedInstance] startUpdating];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (void)didUpdateToLocation:(CLLocation *)newLocation fromLocation:(CLLocation *)oldLocation {
    [latitudeLabel setText:[NSString stringWithFormat:@"Latitude: %f", newLocation.coordinate.latitude]];
    [longitudeLabel setText:[NSString stringWithFormat:@"Longitude: %f", newLocation.coordinate.longitude]];
}
@end
```

## iOS 中的 SQLite 数据库

SQLite 用于在 iOS 上管理数据。它使用 sqlite 查询，使熟悉 SQL 的用户能够更简单地操作数据。

所需步骤

- 步骤 1：创建一个基本的基于视图的应用程序。
- 步骤 2：选择您的项目文件，然后选择 targets，最后在 frameworks 中选择 libsqlite3.dylib 库。
- 步骤 3：通过选择 File > New File... 创建新文件，然后选择 Objective-C 类并单击 Next。
- 步骤 4：将类命名为 DBManager，并将“子类为”设置为 NSObject。
- 步骤 5：单击 Create。
- 步骤 6：对 DBManager.h 进行以下更改：

```objc
#import <Foundation/Foundation.h>
#import <sqlite3.h>

@interface DBManager : NSObject {
    NSString *databasePath;
}

+ (DBManager*)getSharedInstance;
- (BOOL)createDB;
- (BOOL)saveData:(NSString*)registerNumber name:(NSString*)name department:(NSString*)department year:(NSString*)year;
- (NSArray*)findByRegisterNumber:(NSString*)registerNumber;

@end
```

- 步骤 7：对 DBManager.m 进行以下更改：

```objc
#import "DBManager.h"

static DBManager *sharedInstance = nil;
static sqlite3 *database = nil;
static sqlite3_stmt *statement = nil;

@implementation DBManager

+ (DBManager*)getSharedInstance {
    if (!sharedInstance) {
        sharedInstance = [[super allocWithZone:NULL] init];
        [sharedInstance createDB];
    }
    return sharedInstance;
}

- (BOOL)createDB {
    NSString *docsDir;
    NSArray *dirPaths;

    // Get documents directory
    dirPaths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
    docsDir = dirPaths[0];

    // Build path to the database file
    databasePath = [[NSString alloc] initWithString:[docsDir stringByAppendingPathComponent:@"student.db"]];
    BOOL isSuccess = YES;
    NSFileManager *filemgr = [NSFileManager defaultManager];
    if ([filemgr fileExistsAtPath:databasePath] == NO) {
        const char *dbpath = [databasePath UTF8String];
        if (sqlite3_open(dbpath, &database) == SQLITE_OK) {
            char *errMsg;
            const char *sql_stmt = "create table if not exists studentsDetail (regno integer primary key, name text, department text, year text)";
            if (sqlite3_exec(database, sql_stmt, NULL, NULL, &errMsg) != SQLITE_OK) {
                isSuccess = NO;
                NSLog(@"Failed to create the table");
            }
            sqlite3_close(database);
            return isSuccess;
        } else {
            isSuccess = NO;
            NSLog(@"Failed to open/create the database");
        }
    }
    return isSuccess;
}

- (BOOL)saveData:(NSString*)registerNumber name:(NSString*)name department:(NSString*)department year:(NSString*)year {
    const char *dbpath = [databasePath UTF8String];
    if (sqlite3_open(dbpath, &database) == SQLITE_OK) {
        NSString *insertSQL = [NSString stringWithFormat:@"insert into studentsDetail (regno, name, department, year) values (\"%@\",\"%@\",\"%@\",\"%@\")", [registerNumber integerValue], name, department, year];
        const char *insert_stmt = [insertSQL UTF8String];
        sqlite3_prepare_v2(database, insert_stmt, -1, &statement, NULL);
        if (sqlite3_step(statement) == SQLITE_DONE) {
            return YES;
        } else {
            return NO;
        }
        sqlite3_reset(statement);
    }
    return NO;
}

- (NSArray*)findByRegisterNumber:(NSString*)registerNumber {
    const char *dbpath = [databasePath UTF8String];
    if (sqlite3_open(dbpath, &database) == SQLITE_OK) {
        NSString *querySQL = [NSString stringWithFormat:@"select name, department, year from studentsDetail where regno=\"%@\"", registerNumber];
        const char *query_stmt = [querySQL UTF8String];
        NSMutableArray *resultArray = [[NSMutableArray alloc] init];
        if (sqlite3_prepare_v2(database, query_stmt, -1, &statement, NULL) == SQLITE_OK) {
            if (sqlite3_step(statement) == SQLITE_ROW) {
                NSString *name = [[NSString alloc] initWithUTF8String:(const char *)sqlite3_column_text(statement, 0)];
                [resultArray addObject:name];
                NSString *department = [[NSString alloc] initWithUTF8String:(const char *)sqlite3_column_text(statement, 1)];
                [resultArray addObject:department];
                NSString *year = [[NSString alloc] initWithUTF8String:(const char *)sqlite3_column_text(statement, 2)];
                [resultArray addObject:year];
                return resultArray;
            } else {
                NSLog(@"Notfound");
                return nil;
            }
            sqlite3_reset(statement);
        }
    }
    return nil;
}
```

- 步骤 8：更新 ViewController.xib 文件。
- 步骤 9：为上述文本字段创建 IBOutlets。
- 步骤 10：为按钮创建 IBAction。
- 步骤 11：按如下方式更新 ViewController.h：

```objc
#import <UIKit/UIKit.h>
#import "DBManager.h"

@interface ViewController : UIViewController<UITextFieldDelegate> {
    IBOutlet UITextField *regNoTextField;
    IBOutlet UITextField *nameTextField;
    IBOutlet UITextField *departmentTextField;
    IBOutlet UITextField *yearTextField;
    IBOutlet UITextField *findByRegisterNumberTextField;
    IBOutlet UIScrollView *myScrollView;
}

- (IBAction)saveData:(id)sender;
- (IBAction)findData:(id)sender;
@end
```

- 步骤 12：对 ViewController.m 进行以下更改：

```objc
#import "ViewController.h"

@interface ViewController ( )
@end

@implementation ViewController

- (id)initWithNibName:(NSString *)nibNameOrNil bundle:(NSBundle *)nibBundleOrNil {
    self = [super initWithNibName:nibNameOrNil bundle:nibBundleOrNil];
    if (self) {
        // Custom-initialization
    }
    return self;
}

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after the loading the view from its nib.
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)saveData:(id)sender {
    BOOL success = NO;
    NSString *alertString = @"Data Insertion failed";
    if (regNoTextField.text.length > 0 && nameTextField.text.length > 0 && departmentTextField.text.length > 0 && yearTextField.text.length > 0) {
        success = [[DBManager getSharedInstance] saveData:regNoTextField.text name:nameTextField.text department:departmentTextField.text year:yearTextField.text];
    } else {
        alertString = @"Enter all the fields";
    }
    if (success == NO) {
        UIAlertView *alert = [[UIAlertView alloc] initWithTitle:alertString message:nil delegate:nil cancelButtonTitle:@"OK" otherButtonTitles:nil];
        [alert show];
    }
}

- (IBAction)findData:(id)sender {
    NSArray *data = [[DBManager getSharedInstance] findByRegisterNumber:findByRegisterNumberTextField.text];
    if (data == nil) {
        UIAlertView *alert = [[UIAlertView alloc] initWithTitle:@"Data not found" message:nil delegate:nil cancelButtonTitle:@"OK" otherButtonTitles:nil];
        [alert show];
        regNoTextField.text = @"";
        nameTextField.text = @"";
        departmentTextField.text = @"";
        yearTextField.text = @"";
    } else {
        regNoTextField.text = findByRegisterNumberTextField.text;
        nameTextField.text = [data objectAtIndex:0];
        departmentTextField.text = [data objectAtIndex:1];
        yearTextField.text = [data objectAtIndex:2];
    }
}

#pragma mark - Text field delegate
- (void)textFieldDidBeginEditing:(UITextField *)textField {
    [myScrollView setFrame:CGRectMake(20, 60, 400, 300)];
    [myScrollView setContentSize:CGSizeMake(400, 450)];
}

- (void)textFieldDidEndEditing:(UITextField *)textField {
    [myScrollView setFrame:CGRectMake(20, 60, 400, 450)];
}

- (BOOL)textFieldShouldReturn:(UITextField *)textField {
    [textField resignFirstResponder];
    return YES;
}
@end
```

## 在 iOS 上发送电子邮件

我们可以使用 iOS 设备的电子邮件应用程序发送电子邮件。

所需步骤

- 步骤 1：创建一个基本的基于视图的应用程序。





- 第 2 步：选择您的项目文件，然后选择目标，最后选择 MessageUI 框架。
- 第 3 步：在 ViewController.xib 中，创建一个按钮和一个用于发送电子邮件的操作。
- 第 4 步：对 ViewController.h 进行以下更改：

```objc
#import <UIKit/UIKit.h>
#import <MessageUI/MessageUI.h>

@interface ViewController : UIViewController<MFMailComposeViewControllerDelegate> {
    MFMailComposeViewController *mailComposer;
}

- (IBAction)sendMail:(id)sender;

@end
```

- 第 5 步：对 ViewController.m 进行以下更改：

```objc
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (void)sendMail:(id)sender {
    mailComposer = [[MFMailComposeViewController alloc] init];
    mailComposer.mailComposeDelegate = self;
    [mailComposer setSubject:@"Test mail"];
    [mailComposer setMessageBody:@"Testing message for test mail" isHTML:NO];
    [self presentModalViewController:mailComposer animated:YES];
}

#pragma mark - mail compose delegate
- (void)mailComposeController:(MFMailComposeViewController *)controller
    didFinishWithResult:(MFMailComposeResult)result
    error:(NSError *)error {
    if (result) {
        NSLog(@"Result : %d", result);
    }
    if (error) {
        NSLog(@"Error : %@", error);
    }
    [self dismissModalViewControllerAnimated:YES];
}
@end
```

点击“发送电子邮件”后，我们将看到输出。

## iOS 中的音频和视频

音频和视频在当今技术中非常流行。iOS 通过 AVFoundation.framework 和 MediaPlayer.framework 支持音频和视频。

涉及的步骤

- 第 1 步：创建一个基本的基于视图的应用程序。
- 第 2 步：选择您的项目文件、目标，然后选择 AVFoundation.framework 和 MediaPlayer.framework。
- 第 3 步：在 ViewController.xib 中，添加两个按钮和一个用于播放音频和视频的操作。
- 第 4 步：对 ViewController.h 进行以下更改：

```objc
#import <UIKit/UIKit.h>
#import <AVFoundation/AVFoundation.h>
#import <MediaPlayer/MediaPlayer.h>

@interface ViewController : UIViewController {
    AVAudioPlayer *audioPlayer;
    MPMoviePlayerViewController *moviePlayer;
}
- (IBAction)playAudio:(id)sender;
- (IBAction)playVideo:(id)sender;
@end
```

- 第 5 步：对 ViewController.m 进行以下更改：

```objc
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)playAudio:(id)sender {
    NSString *path = [[NSBundle mainBundle]
        pathForResource:@"audioTest" ofType:@"mp3"];
    audioPlayer = [[AVAudioPlayer alloc]
        initWithContentsOfURL:
    [NSURL fileURLWithPath:path] error:NULL];
    [audioPlayer play];
}

- (IBAction)playVideo:(id)sender {
    NSString *path = [[NSBundle mainBundle]
        pathForResource:
    @"videoTest" ofType:@"mov"];
    moviePlayer = [[MPMoviePlayerViewController alloc]
        initWithContentURL:[NSURL
        fileURLWithPath:path]];
    [self presentModalViewController:moviePlayer
        animated:NO];
}
@end
```

请记住，我们必须包含音频和视频文件，以确保获得所需的结果。

当我们单击播放视频按钮时，我们将看到输出。
当我们按下播放按钮时，我们将听到声音。

## iOS 中的文件处理

由于无法使用程序直观地演示文件管理，因此此处详细介绍了管理文件的基本技术。需要注意的是，在 Objective-C 中，应用程序包仅具有读取权限，我们将无法编辑文件。您仍然可以对应用程序的文档目录进行更改。

### 文件处理方法

以下详细介绍了访问和修改文件的技术。为了实现所需操作，我们必须将 FilePath1、FilePath2 和 FilePath 字符串更改为所需的完整文件路径。

#### 检查 Objective-C 中给定路径的文件是否存在

```objc
NSFileManager *fileManager = [NSFileManager defaultManager];

// Get the documents directory

NSArray *directoryPaths =
NSSearchPathForDirectoriesInDomains
(NSDocumentDirectory, NSUserDomainMask, YES);
NSString *documentsDirectoryPath = [directoryPaths
objectAtIndex:0];

if ([fileManager fileExistsAtPath:@""] == YES) {
    NSLog(@"*File exists*");
}
```

#### 比较两个文件的内容

```objc
if ([fileManager contentsEqualAtPath:@"FilePath1"
    andPath:@"FilePath2"]) {
    NSLog(@"*Same-content*");
}
```

#### 检查文件是否可写、可读和可执行

```objc
if ([fileManager isWritableFileAtPath:@"FilePath"]) {
    NSLog(@"@isWritable*");
}

if ([fileManager isReadableFileAtPath:@"FilePath"]) {
    NSLog(@"@isReadable*");
}

if ([fileManager isExecutableFileAtPath:@"FilePath"]) {
    NSLog(@"@isExecutable*");
}
```

#### 移动文件

```objc
if ([fileManager moveItemAtPath:@"FilePath1"
    toPath:@"FilePath2" error:NULL]) {
    NSLog(@"@Moved-successfully*");
}
```

#### 复制文件

```objc
if ([fileManager copyItemAtPath:@"FilePath1"
    toPath:@"FilePath2" error:NULL]) {
    NSLog(@"@Copied-successfully*");
}
```

#### 删除文件

```objc
if ([fileManager removeItemAtPath:@"FilePath"
    error:NULL]) {
    NSLog(@"@Removed-successfully*");
}
```

#### 读取文件

```objc
NSData *data = [fileManager contentsAtPath:@"Path"];
```

#### 写入文件

```objc
[fileManager createFileAtPath:@"" contents:data
    attributes:nil];
```

## 在 iOS 上访问地图

地图通常有助于定位地点。MapKit 框架用于将地图集成到 iOS 中。

涉及的步骤

- 第 1 步：开发一个基本的基于视图的应用程序。
- 第 2 步：选择我们的项目文件，然后选择目标，最后选择 MapKit 框架。
- 第 3 步：我们还需要包含 CoreLocation.framework。
- 第 4 步：将 MapView 插入到 ViewController.xib 并创建名为 mapView 的 ibOutlet。
- 第 5 步：选择“文件”>“新建文件”以创建新文件。接下来，选择 Objective-C 类。
- 第 6 步：将类命名为 MapAnnotation，父类为 NSObject。
- 第 7 步：单击“创建”按钮。
- 第 8 步：对 MapAnnotation.h 进行以下更改：

```objc
#import <Foundation/Foundation.h>
#import <MapKit/MapKit.h>

@interface MapAnnotation : NSObject<MKAnnotation>
@property (nonatomic, strong) NSString *title;
@property (nonatomic, readonly) CLLocationCoordinate2D coordinate;

- (id)initWithTitle:(NSString *)title
    andCoordinate:(CLLocationCoordinate2D)coordinate2d;

@end
```

- 第 9 步：对 MapAnnotation.m 进行以下更改：

```objc
#import "MapAnnotation.h"

@implementation MapAnnotation

- (id)initWithTitle:(NSString *)title andCoordinate:
    (CLLocationCoordinate2D)coordinate2d {
    self.title = title;
    self.coordinate = coordinate2d;
    return self;
}
@end
```

- 第 10 步：对 ViewController.h 进行以下更改：

```objc
#import <UIKit/UIKit.h>
#import <MapKit/MapKit.h>
#import <CoreLocation/CoreLocation.h>

@interface ViewController : UIViewController<MKMapViewDelegate> {
    MKMapView *mapView;
}
@end
```

- 第 11 步：对 ViewController.m 进行以下更改：

```objc
#import "ViewController.h"
#import "MapAnnotation.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    [MapViewDidLoad];
    mapView = [[MKMapView alloc] initWithFrame:
    CGRectMake(20, 110, 320, 310)];
    mapView.delegate = self;
    mapView.centerCoordinate =
    CLLocationCoordinate2DMake(38.32, -142.02);
    mapView.mapType = MKMapTypeHybrid;
    CLLocationCoordinate2D location;
    location.latitude = (double) 38.32239;
    location.longitude = (double) -142.023919;

    // Add the annotation to our map view
    MapAnnotation *newAnnotation = [[MapAnnotation alloc]
    initWithTitle:@"Apple Headquarters"
    andCoordinate:location];
}
@end





```
[mapView addAnnotation:newAnnotation];
CLLocationCoordinate2D location2;
location2.latitude = (double) 38.323239;
location2.longitude = (double) -142.023919;
MapAnnotation *newAnnotation2 = [[MapAnnotation alloc]
initWithTitle:@"Test annotation"
andCoordinate:location2];
[mapView addAnnotation:newAnnotation2];
[self.view addSubview:mapView];
}

// When map annotation point is added, zoom it
(1500 range)
- (void)mapView:(MKMapView *)mv
didAddAnnotationViews:(NSArray *)views {
MKAnnotationView *annotationView = [views objectAtIndex:0];
id <MKAnnotation> mp = [annotationView annotation];
MKCoordinateRegion region =
MKCoordinateRegionMakeWithDistance
([mp coordinate], 1500, 1500);
[mv setRegion:region animated:YES];
[mv selectAnnotation:mp animated:YES];
}

- (void)didReceiveMemoryWarning {
[super didReceiveMemoryWarning];
// Dispose of any resources that can recreate.
}
@end
```

## iOS 应用内购买

应用内购买用于获取额外内容或升级应用程序的功能。

涉及的步骤

- Step 1: 确保在 iTunes Connect 中拥有唯一的 App ID，并在 Xcode 中使用相应的配置文件更新应用程序的 bundle ID 和代码签名。
- Step 2: 创建新应用程序并更新其信息。更多信息可在 Apple 的 Add new apps 文档中查阅。
- Step 3: 现在在应用程序的“Manage In-App Purchase”页面中添加新产品以进行应用内购买。
- Step 4: 确保已设置应用程序的银行信息。应用内购买正常运行必须配置此信息。使用应用 iTunes Connect 页面上的 Manage Users 选项创建测试用户帐户。
- Step 5: 以下步骤涉及处理代码并为我们的应用内购买设计用户界面。
- Step 6: 使用 iTunes Connect 中指定的 bundle identifier 创建单视图应用程序。
- Step 7: 更新 ViewController.xib 文件。
- Step 8: 为三个标签和按钮创建 IBOutlet。将它们命名为 productTitleLabel、productDescriptionLabel、productPriceLabel 和 purchaseButton。
- Step 9: 选择我们的项目文件，然后是 targets，最后是 StoreKit framework。
- Step 10: 对 ViewController.h 进行以下更改：

```
#import <UIKit/UIKit.h>
#import <StoreKit/StoreKit.h>

@interface ViewController : UIViewController <SKProductsRequestDelegate, SKPaymentTransactionObserver> {
    SKProductsRequest *productsRequest;
    NSArray *validProducts;
    UIActivityIndicatorView *activityIndicatorView;
    IBOutlet UILabel *productTitleLabel;
    IBOutlet UILabel *productDescriptionLabel;
    IBOutlet UILabel *productPriceLabel;
    IBOutlet UIButton *purchaseButton;
}

- (void)fetchAvailableProducts;
- (BOOL)canMakePurchases;
- (void)purchaseMyProduct:(SKProduct*)product;
- (IBAction)purchase:(id)sender;
@end
```

- Step 11: 对 ViewController.m 进行以下更改：

```
#import "ViewController.h"
#define KTutorialPointProductID @"com.tutorialPoints.testApp.testProduct"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    // Adding the activity indicator
    activityIndicatorView = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleWhiteLarge];
    activityIndicatorView.center = self.view.center;
    [activityIndicatorView hidesWhenStopped];
    [self.view addSubview:activityIndicatorView];
    [activityIndicatorView startAnimating];

    //Hide the purchase button initially
    purchaseButton.hidden = YES;
    [self fetchAvailableProducts];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (void)fetchAvailableProducts {
    NSSet *productIdentifiers = [NSSet setWithObjects:kTutorialPointProductID,nil];
    productsRequest = [[SKProductsRequest alloc] initWithProductIdentifiers:productIdentifiers];
    productsRequest.delegate = self;
    [productsRequest start];
}

- (BOOL)canMakePurchases {
    return [SKPaymentQueue canMakePayments];
}

- (void)purchaseMyProduct:(SKProduct*)product {
    if ([self canMakePurchases]) {
        SKPayment *payment = [SKPayment paymentWithProduct:product];
        [[SKPaymentQueue defaultQueue] addTransactionObserver:self];
        [[SKPaymentQueue defaultQueue] addPayment:payment];
    } else {
        UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:@"Purchases are disabled in your device" message:nil delegate:self cancelButtonTitle:@"Ok" otherButtonTitles:nil];
        [alertView show];
    }
}

- (IBAction)purchase:(id)sender {
    [self purchaseMyProduct:[validProducts objectAtIndex:0]];
    purchaseButton.enabled = NO;
}

#pragma mark StoreKit Delegate

- (void)paymentQueue:(SKPaymentQueue *)queue updatedTransactions:(NSArray *)transactions {
    for (SKPaymentTransaction *transaction in transactions) {
        switch (transaction.transactionState) {
            case SKPaymentTransactionStatePurchasing:
                NSLog(@"Purchasing");
                break;
            case SKPaymentTransactionStatePurchased:
                if ([transaction.payment.productIdentifier isEqualToString:kTutorialPointProductID]) {
                    NSLog(@"Purchased ");
                    UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:@"Purchase is completed" message:nil delegate:self cancelButtonTitle:@"Ok" otherButtonTitles:nil];
                    [alertView show];
                }
                [[SKPaymentQueue defaultQueue] finishTransaction:transaction];
                break;
            case SKPaymentTransactionStateRestored:
                NSLog(@"Restored ");
                [[SKPaymentQueue defaultQueue] finishTransaction:transaction];
                break;
            case SKPaymentTransactionStateFailed:
                NSLog(@"Purchase failed ");
                break;
            default:
                break;
        }
    }
}

- (void)productsRequest:(SKProductsRequest *)request didReceiveResponse:(SKProductsResponse *)response {
    SKProduct *validProduct = nil;
    int counts = [response.products count];
    if (counts > 0) {
        validProducts = response.products;
        validProducts = [response.products objectAtIndex:0];
        if ([validProduct.productIdentifier isEqualToString:kTutorialPointProductID]) {
            [productTitleLabel setText:[NSString stringWithFormat:@"Product Title: %@", validProduct.localizedTitle]];
            [productDescriptionLabel setText:[NSString stringWithFormat:@"Product Desc: %@", validProduct.localizedDescription]];
            [productPriceLabel setText:[NSString stringWithFormat:@"Product Price: %@", validProduct.price]];
        } else {
            UIAlertView *tmp = [[UIAlertView alloc] initWithTitle:@"Not-Available" message:@"No products to purchased" delegate:self cancelButtonTitle:nil otherButtonTitles:@"OK", nil];
            [tmp show];
        }
        [activityIndicatorView stopAnimating];
        purchaseButton.hidden = NO;
    }
}
@end
```

注意：我们必须将 kTutorialPointProductID 的值更改为为我们的应用内购买建立的 productID。我们可以通过修改 fetchAvailableProducts 中 productIdentifiers 的 NSSet 来添加多个产品。以相同的方式处理我们添加的 product ID 的购买相关操作。

检查我们是否已从设置屏幕登出您的帐户。当我们点击 Initiate Purchase 按钮时，选择 Use Existing Apple ID。输入测试帐户的正确用户名和密码。几秒钟后，我们将收到以下通知。

产品成功购买后，我们将收到一个警报。在显示此通知的位置，我们可以查看更改应用程序功能所需的代码。

## iOS iAd 集成

Apple 服务器使用 iAd 投放广告。iAd 协助我们从 iOS 应用程序中产生收入。

iAd 集成涉及的步骤

- Step 1: 开发一个基本的基于视图的应用程序。
- Step 2: 选择我们的项目文件，然后是 targets，最后是 frameworks 中的 iAd.framework。
- Step 3: 对 ViewController.h 进行以下更改：

```
#import <UIKit/UIKit.h>
#import <iAd/iAd.h>

@interface ViewController : UIViewController<ADBannerViewDelegate> {
    ADBannerView *bannerView;
}
@end
```

- Step 4: 对 ViewController.m 进行以下更改：

```
#import "ViewController.h"

@interface ViewController ()
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    bannerView = [[ADBannerView alloc] initWithFrame:CGRectMake(0, 0, 330, 60)];
```



```
// Optional to set background color to clear the color
[bannerView setBackgroundColor:[UIColor clearColor]];
[self.view addSubview:bannerView];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

#pragma mark - AdViewDelegates

- (void)bannerView:(ADBannerView *)banner didFailToReceiveAdWithError:(NSError *)error {
    NSLog(@"The Error loading");
}

- (void)bannerViewDidLoadAd:(ADBannerView *)banner {
    NSLog(@"The Ad loaded");
}

- (void)bannerViewWillLoadAd:(ADBannerView *)banner {
    NSLog(@"The Ad will load");
}

- (void)bannerViewActionDidFinish:(ADBannerView *)banner {
    NSLog(@"The Ad did finish");
}
@end
```

## GameKit 在 iOS 中

GameKit 是一个为 iOS 应用程序提供排行榜、成就等更多功能的框架。在本教程中，我们将描述安装排行榜和更改分数所需的步骤。

涉及的步骤

- 步骤 1：确保在 iTunes Connect 中拥有唯一的 App ID，并在 Xcode 中使用相关的配置文件更新应用程序的包 ID 和代码签名。
- 步骤 2：创建新应用程序并编辑其详细信息。我们可以在 apple-add new applications 文档中了解更多关于此内容的信息。
- 步骤 3：在应用程序页面的“管理游戏中心”中设置排行榜，添加单个排行榜并指定排行榜 ID 和分数类型。这里我们提供排行榜 ID。
- 步骤 4：以下阶段与处理代码和为我们的应用程序开发 UI 相关。
- 步骤 5：创建单视图应用程序，并输入 iTunes Connect 中给出的标识符作为包标识符。
- 步骤 6：更新 ViewController.xib。
- 步骤 7：选择我们的项目文件，然后是目标，最后是 GameKit.framework。
- 步骤 8：为新插入的按钮创建 IBAction。
- 步骤 9：对 ViewController.h 文件进行以下更改：

```
#import <UIKit/UIKit.h>
#import <GameKit/GameKit.h>

@interface ViewController : UIViewController <GKLeaderboardViewControllerDelegate>

- (IBAction)updateScore:(id)sender;
- (IBAction)showLeaderBoard:(id)sender;

@end
```

- 步骤 10：对 ViewController.m 进行以下更改：

```
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    if ([GKLocalPlayer localPlayer].authenticated == NO) {
        [[GKLocalPlayer localPlayer] authenticateWithCompletionHandler:^(NSError *error) {
            NSLog(@"Error%@", error);
        }];
    }
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (void)updateScore:(int64_t)score forLeaderboardID:(NSString *)category {
    GKScore *scoreObj = [[GKScore alloc] initWithCategory:category];
    scoreObj.value = score;
    scoreObj.context = 0;

    [scoreObj reportScoreWithCompletionHandler:^(NSError *error) {
        // Comment code can be added here
        UIAlertView *alert = [[UIAlertView alloc] initWithTitle:nil message:@"Score Updated Successfully!"
                                                        delegate:self cancelButtonTitle:@"Ok" otherButtonTitles:nil];
        [alert show];
    }];
}

- (IBAction)updateScore:(id)sender {
    [self updateScore:200 forLeaderboardID:@"tutorialsPoint"];
}

- (IBAction)showLeaderBoard:(id)sender {
    GKLeaderboardViewController *leaderboardViewController = [[GKLeaderboardViewController alloc] init];
    leaderboardViewController.leaderboardDelegate = self;
    [self presentModalViewController:leaderboardViewController animated:YES];
}

#pragma mark - GameKit delegates

- (void)leaderboardViewControllerDidFinish:(GKLeaderboardViewController *)viewController {
    [self dismissModalViewControllerAnimated:YES];
}
@end
```

## iOS 中的故事板

iOS 5 引入了故事板。当我们使用故事板时，应将部署目标设置为 5.0 或更高版本。故事板帮助我们创建应用程序的所有屏幕，并在单个界面 MainStoryboard.storyboard 下将它们连接起来。它还有助于减少推送和显示视图控制器的代码量。

涉及的步骤

- 步骤 1：创建单视图应用程序，并在创建应用程序时确保选中了故事板复选框。
- 步骤 2：选择带有单个视图控制器的 MainStoryboard.storyboard。在添加另一个视图控制器后更新视图控制器。
- 步骤 3：现在，链接两个视图控制器。右键单击“显示模态”按钮，并将其移动到左侧视图控制器的右侧视图控制器。
- 步骤 4：从显示的三个选项中选择一个模态。
- 步骤 5：对 ViewController.h 进行以下更改：

```
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController

-(IBAction)done:(UIStoryboardSegue *)segue;

@end
```

- 步骤 6：对 ViewController.m 进行以下更改：

```
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)done:(UIStoryboardSegue *)segue {
    [self.navigationController popViewControllerAnimated:YES];
}

@end
```

- 步骤 7：选择 MainStoryboard.storyboard，右键单击右侧视图控制器上的“退出”按钮，然后选择“完成”并将其与返回按钮链接。

## iOS 中的自动布局

iOS 6.0 中添加了自动布局。使用自动布局时，我们应将部署目标设置为 6.0 或更高版本。自动布局允许我们设计兼容多种方向和设备的界面。

### 我们示例的目标

我们将添加两个按钮，位于距屏幕中心特定距离的位置。此外，我们将尝试添加一个可调整大小的文本框，位于按钮上方特定距离的位置。

### 我们的策略

我们将向代码中添加一个文本框、两个按钮及其各自的约束。每个 UI 元素的约束将被生成并应用到父视图。为了获得所需的结果，我们必须为添加的每个 UI 项目禁用自动调整大小。

### 涉及的步骤

- 步骤 1：创建基本的基于视图的应用程序。
- 步骤 2：我们将仅修改 ViewController.m，如下所示：

```
#import "ViewController.h"

@interface ViewController ()
@property (nonatomic, strong) UIButton *leftButton;
@property (nonatomic, strong) UIButton *rightButton;
@property (nonatomic, strong) UITextField *textfield;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    UIView *superview = self.view;

    /*1. Create leftButton and add to view*/
    self.leftButton = [UIButton buttonWithType:UIButtonTypeRoundedRect];
    self.leftButton.translatesAutoresizingMaskIntoConstraints = NO;
    [self.leftButton setTitle:@"LeftButton" forState:UIControlStateNormal];
    [self.view addSubview:self.leftButton];

    /* 2. Constraint to the position LeftButton's X*/
    NSLayoutConstraint *leftButtonXConstraint = [NSLayoutConstraint constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterX relatedBy:NSLayoutRelationGreaterThanOrEqual toItem:superview attribute:NSLayoutAttributeCenterX multiplier:1.0 constant:-60.0f];

    /* 3. Constraint to the position LeftButton's Y*/
    NSLayoutConstraint *leftButtonYConstraint = [NSLayoutConstraint constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterY relatedBy:NSLayoutRelationEqual toItem:superview attribute:NSLayoutAttributeCenterY multiplier:1.0f constant:0.0f];

    /* 4. Add constraints to the button's supervisor*/
    [superview addConstraints:@[leftButtonXConstraint, leftButtonYConstraint]];

    /* 5. Create the rightButton and add to our view*/
    self.rightButton = [UIButton buttonWithType:UIButtonTypeRoundedRect];
    self.rightButton.translatesAutoresizingMaskIntoConstraints = NO;
    [self.rightButton setTitle:@"RightButton" forState:UIControlStateNormal];
    [self.view addSubview:self.rightButton];

    /* 6. Constraint to the position RightButton's X*/
    NSLayoutConstraint *rightButtonXConstraint = [NSLayoutConstraint constraintWithItem:self.rightButton attribute:NSLayoutAttributeCenterX relatedBy:NSLayoutRelationGreaterThanOrEqual toItem:superview attribute:NSLayoutAttributeCenterX multiplier:1.0 constant:60.0f];

    /* 7. Constraint to the position RightButton's Y*/
    rightButtonXConstraint.priority = UILayoutPriorityDefaultHigh;
    NSLayoutConstraint *centerYMyConstraint = [NSLayoutConstraint constraintWithItem:self.rightButton attribute:NSLayoutAttributeCenterY relatedBy:NSLayoutRelationGreaterThanOrEqual toItem:superview attribute:NSLayoutAttributeCenterY multiplier:1.0f constant:0.0f];
    [superview addConstraints:@[centerYMyConstraint, rightButtonXConstraint]];
```




```
//8. Add the Text field
self.textfield = [[UITextField alloc]initWithFrame:
CGRectMake(0, 100, 100, 30)];
self.textfield.borderStyle =
UITextBorderStyleRoundedRect;
self.textfield.
translatesAutoresizingMaskIntoConstraints = NO;
[self.view addSubview:self.textfield];

//9. The Text field Constraints
NSLayoutConstraint *textFieldTopConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview
attribute:NSLayoutAttributeTop multiplier:1.0
constant:60.0f];
NSLayoutConstraint *textFieldBottomConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:self.rightButton
attribute:NSLayoutAttributeTop multiplier:0.8
constant:-60.0f];
NSLayoutConstraint *textFieldLeftConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeLeft
relatedBy:NSLayoutRelationEqual toItem:superview
attribute:
NSLayoutAttributeLeft multiplier:1.0
constant:30.0f];
NSLayoutConstraint *textFieldRightConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeRight
relatedBy:NSLayoutRelationEqual toItem:superview
attribute:
NSLayoutAttributeRight multiplier:1.0
constant:-30.0f];
```

[superview addConstraints:@
[textFieldBottomConstraint,
textFieldLeftConstraint, textFieldRightConstraint,
textFieldTopConstraint]];
}
- (void)didReceiveMemoryWarning {
[super didReceiveMemoryWarning];
// Dispose of any resources that can recreate.
}
@end

重要提示：在第 1、5 和 8 步中，我们只是以编程方式创建了两个按钮和一个文本字段。

在后续阶段中，我们设置约束并将其应用到相关的超级视图（本质上是自身视图）。这里描绘了左侧按钮之一的限制。

```
NSLayoutConstraint *leftButtonXConstraint =
[NSLayoutConstraint
constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterX
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview attribute:
NSLayoutAttributeCenterX multiplier:1.0
constant: -70.0f];
```

我们有 constraintWithItem 和 toItem，用于确定要限制的 UI 组件。attribute 决定两个项目如何连接。“relatedBy”决定特性对组件的影响程度。multiplier 是乘数因子，constant 是添加的常量。

在上述示例中，leftButton 的 X 始终大于或等于相对于超级视图中心的 –60 像素。其他限制以相同方式定义。

## iOS 上的 Twitter 和 Facebook

Twitter 现已包含在 iOS 5.0 中，而 Facebook 集成到 iOS 6.0 中。我们的教程中使用了 Apple 提供的类，Twitter 和 Facebook 的部署目标分别为 iOS 5.0 和 iOS 6.0。

## 所需步骤

- 步骤 1：开发一个基本的基于视图的应用程序。
- 步骤 2：选择项目文件，然后选择目标，将 Social.framework 和 Accounts.framework 添加到框架列表中。
- 步骤 3：为名为 facebookPost 和 twitterPost 的两个按钮创建 ibActions。
- 步骤 4：对 ViewController.h 进行以下更改：

```objc
#import <Social/Social.h>
#import <Accounts/Accounts.h>
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController

- (IBAction)twitterPost :(id) sender;
- (IBAction)facebookPost :(id) sender;

@end
```

- 步骤 5：对 ViewController.m 进行以下更改：

```objc
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)facebookPost :(id) sender {
    SLComposeViewController *controller =
    [SLComposeViewController
    composeViewControllerForServiceType:SLServiceTypeFacebook];
    SLComposeViewControllerCompletionHandler
    myBlock =
    ^(SLComposeViewControllerResult result) {
    if (result ==
    SLComposeViewControllerResultCancelled) {
    NSLog(@"Cancelled");
    } else {
    NSLog(@"Done");
    }
    [controller dismissViewControllerAnimated:
    YES completion:nil];
    };
    controller.completionHandler = myBlock;

    //Adding Text to the facebook post value from iOS
    [controller setInitialText:@"My test post"];

    //Adding the URL to the facebook post value from the iOS
    [controller addURL:[NSURL
    URLWithString:@"http://www.test.com"]];

    //Adding Text to the facebook post value from the iOS
    [self presentViewController:controller
    animated:YES completion:nil];
}

-(IBAction)twitterPost:(id) sender {
    SLComposeViewController *tweetSheet =
    [SLComposeViewController
    composeViewControllerForServiceType:SLServiceTypeTwitter];
    [tweetSheet setInitialText:@"My test tweet"];
    [self presentModalViewController:tweetSheet
    animated:YES];
}
@end
```

## iOS 中的内存管理

最初，iOS 的内存管理是非 ARC（自动引用计数），需要我们保留和释放对象。现在它支持 ARC，我们不再需要保留和释放对象。编译时间由 Xcode 自动处理。

## 内存管理挑战

根据 Apple 文档，两个最重要的内存管理问题是：

- 释放或擦除当前正在使用的数据。这通常会导致应用程序崩溃或用户数据损坏。
- 内存泄漏是由不释放非活动数据引起的。当分配的内存不再被使用但未被释放时，就会发生内存泄漏。泄漏会导致您的应用程序消耗越来越多的内存，这可能导致系统性能不佳或（在 iOS 中）终止我们的应用程序。

## 内存管理规则

- 当我们生成的项目不再需要时，我们有责任释放它们。
- Retain 用于获取您未创建的对象的所有权。当这些项目不再需要时，也必须释放它们。
- 不要释放我们不拥有的项目。

## 在 ARC 中处理内存

在 ARC 中，我们不需要使用 release 和 retain。因此，当视图控制器被删除时，其所有关联对象都将被释放。同样，任何对象的子对象在其父对象被释放时也会被释放。请注意，如果其他类持有某个类对象的强引用，则整个类不会被释放。因此，建议为委托使用弱引用。

## 内存管理工具

通过使用 Xcode 仪表工具，分析内存利用率。它具有活动监视器、分配、泄漏和僵尸对象等功能。

## 内存分配的分析方法

- 步骤 1：启动现有应用程序。
- 步骤 2：选择 Product，然后选择 Profile。
- 步骤 3：在下一页中，选择 Allocations，然后选择 Profile。
- 步骤 4：我们将查看各种对象的内存分配情况。
- 步骤 5：我们可以在视图控制器之间切换，以查看内存是否被适当释放。
- 步骤 6：同样，我们可以使用 Activity Monitor 代替 Allocations 来观察分配给应用程序的总内存。
- 步骤 7：我们可以使用这些工具访问内存使用情况并定位任何泄漏。

## iOS 中的应用程序调试

在开发应用程序时，我们可能会犯错，导致许多故障。我们必须调试程序以纠正这些问题或缺陷。

## 选择调试器

Xcode 包含两个调试器，即 GDB 和 LLDB。GDB 是默认的调试器类型。LLDB 是包含在开源 LLVM 编译器项目中的调试器。“编辑活动方案”选项允许您修改调试器。

## 如何定位编码错误

我们必须构建应用程序并编译代码，以识别与编码相关的问题。如果代码包含错误，编译器将显示所有消息、错误、警告和潜在原因。单击 Product，然后单击 Analyze，以发现应用程序中的可能缺陷。

## 设置断点

断点使我们能够确定应用程序对象的各种状态，从而便于识别多种问题，包括逻辑错误。只需单击行号即可建立断点。要删除断点，请单击并将其拖出文档。





当我们启动程序并按下 playVideo 按钮时，程序将在我们设置断点的行号处暂停。当命中断点时，它允许用户评估应用程序的当前状态。

确定哪个线程触发了断点非常简单。你可以在底部看到 self、sender 等对象，它们携带相关对象的值，我们可以展开其中一些对象以查看其状态。

单击继续按钮（最左侧的按钮）以继续运行应用程序。

当我们启动程序并按下 playVideo 按钮时，程序将在我们设置断点的行号处暂停。当命中断点时，它允许我们评估应用程序的当前状态。

确定哪个线程触发了断点非常简单。你可以在底部看到 self、sender 等对象，它们携带相关对象的值，我们可以展开其中一些对象以查看其状态。

单击继续按钮（最左侧的按钮）以继续运行应用程序。

## 断点异常

我们还有异常断点，它会导致应用程序在异常发生处暂停。选择调试导航器后，我们可以通过单击添加按钮来设置异常断点。然后必须选择添加异常断点。

## 在 iOS 应用中，我们可能会使用 Google API

在 Objective-C 中，Drive、Gmail 等一些 Google 服务拥有公共 API，用于构建允许用户与这些服务中的数据交互的应用。要使用这些服务，应用程序必须实现 OAuth 2.0 客户端流之一，以获得用户批准和提供 API 访问权限的访问令牌。

为了为已登录用户获取访问令牌，我们可以使用 Google Sign-In 库，该库实现了 OAuth 2.0 流程。

### 开始之前

我们必须先完成基本的 Google Sign-In 集成。

- 1. 确定已授予哪些范围：在调用 Google API 之前，使用 GIDGoogleUser 的 grantedScopes 属性查看已授予我们应用哪些范围。

```
NSString *driveScope = @"https://www.googleapis.com/auth/drive.readonly";

// Check if user has granted Drive scope
if (![user.grantedScopes containsObject:driveScope]) {
// request the additional drive scope
}
```

无论用户是否授权了特定范围，我们可能需要请求额外范围以支持特定交互。

- 2. 请求额外范围：如果需要请求更多范围，请使用 addScopes:presentingViewController:callback: 或 addScopes:presentingViewController:presentingWindow:callback: 方法要求用户允许我们的应用获得更多访问权限。

例如，要通过 Objective-C 请求对用户 Drive 的只读访问权限：

```
NSString *additionalScopes = @[ @"https://www.googleapis.com/auth/drive.readonly" ];
[GIDSignIn.sharedInstance
addScopes:additionalScopes
presentingViewController:self
callback: ^(GIDGoogleUser * _Nullable user,
_Nullable error) {
if (error) { return; }
if (user == nil) { return; }
// Check if the user granted access to the
scopes we requested.
});
```

- 3. 使用新令牌进行 API 调用：将 Google API 请求包装在 doWithFreshTokens: 块中，以确保它们始终拥有有效的访问令牌。

```
[user.authentication doWithFreshTokens: ^(GIDAuthentication * _Nullable authentication,
NSError * _Nullable error) {
if (error) { return; }
if (authentication == nil) { return; }

// Get an access token to attach it to a REST
or gRPC request.
NSString *accessToken = authentication.
accessToken;

// Or, get object that conforms to
GTMFetcherAuthorizationProtocol for
// use with GTMAppAuth and Google APIs client
library.
id<GTMFetcherAuthorizationProtocol> authorizer
= [authentication fetcherAuthorizer];
];
```

通过在 REST 或 gRPC 请求的标头中包含访问令牌（Authorization: Bearer ACCESS TOKEN）或使用 Google API 客户端库中的提取器授权器来调用 API。

本章介绍了 Objective-C 中的 iOS 以及使用 Google API 及其相关代码。

### 注意

- 1. Google 身份

## 参考文献

- 1. 如何在 iOS 中使用 Objective-C？ - https://intellipaat.com/blog/tutorial/ios-tutorial/objective-c/#:~:text=Objective%20C%20is%20used%20in%20functions%20%20and%20%20control%20flow%20%20constructs, 访问于 2022 年 5 月 10 日。
- 2. iOS - Objective-C - https://www.tutorialspoint.com/ios/ios_objective_c.htm, 访问于 2022 年 5 月 10 日。
- 3. 构建你的第一个 iOS 应用程序 – https://livebook.manning.com/book/objective-c-fundamentals/chapter-1/, 访问于 2022 年 5 月 10 日。
- 4. iOS – Objective-C - https://developer.mixpanel.com/docs/ios-objective-c-quickstart, 访问于 2022 年 5 月 10 日。
- 5. 如何在 Objective-C 中创建委托？ - https://stackoverflow.com/questions/6266898/how-do-i-create-delegates-in-objective-c#:~:text=To%20create%20a%20delegate%20in%20Objective-C%20you%20define,%20as%20you%20implementing%20the%20delegate%20protocol,&text=Then%20you%20%20could%20create%20an,MyClass%20alloc%20init%5D%3B%20myWebView, 访问于 2022 年 5 月 10 日。
- 6. Objective-C 委托示例 – https://eezytutorials.com/ios/objective-c/objective-c-delegation-by-example.php?Y1RG63ZBZiU, 访问于 2022 年 5 月 10 日。
- 7. iOS – UI 元素 - https://www.tutorialspoint.com/ios/ios_ui_elements.htm, 访问于 2022 年 5 月 11 日。
- 8. 介绍 Objective-C UI – https://www.swiftbysundell.com/special/introducing-objective-c-ui/, 访问于 2022 年 5 月 11 日。
- 9. 基本 UI 元素 – https://www.coursera.org/lecture/ios-app-development-basics/basic-ui-elements-zgbda, 访问于 2022 年 5 月 11 日。
- 10. iOS – 加速度计 – https://www.tutorialspoint.com/ios/ios_accelerometer.htm, 访问于 2022 年 5 月 11 日。
- 11. 使用 iOS 应用程序发送电子邮件 – https://www.javatpoint.com/sending-email-using-ios-application, 访问于 2022 年 5 月 11 日。
- 12. iOS – 访问地图 – https://www.tutorialspoint.com/ios/ios_accessing_maps.htm, 访问于 2022 年 5 月 12 日。
- 13. iOS – iAd 集成 – https://www.tutorialspoint.com/ios/ios_iad_integration.htm, 访问于 2022 年 5 月 12 日。
- 14. Auto Layout 基础 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjdpi7jy_T6AhU1RmwGHQJDDwYQFnoECCMQAQ&url=https%3A%2F%2Fguides.codepath.com%2Fios%2FAuto-Layout-Basics&usg=AOvVaw2KHy1Yb7RSSvfTGEDRTNB4, 访问于 2022 年 5 月 12 日。
- 15. 使用 Objective-C 以编程方式设置约束 – https://stackoverflow.com/questions/51989666/constraints-programmatically-with-objective-c, 访问于 2022 年 5 月 12 日。
- 16. 仅使用 Auto Layout 构建应用 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjbv-CIzPT6AhX6TWwGHQBAASC0FnoECCAQAQ&url=https%3A%2F%2Fwww.raywenderlich.com%2F6004856-building-an-app-with-only-code-using-auto-layout&usg=AOvVaw3nHluzcAAJD2dDvpbBeFae, 访问于 2022 年 5 月 12 日。

![](img/71198cb7d44aaff73322e67f971b537e_196_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 函数式编程

## 本章内容

- 编写方法
- 基于项目的示例

在上一章中，我们讨论了 Objective-C 中的接口和 API，在本章中，我们将介绍函数式编程。

对象-函数式编程是一种编程技术，强调对象转换，并采用面向对象和函数式的工具与理念来实现这一点。总体上创建副作用，特别是修改对象和对象引用的情况很少发生，尽可能对代码的其他部分保持透明，并且尽可能远离转换代码。

数据与行为被结合在一起，并且在可行的地方使用访问修饰符来仅启用合理的依赖。使用函数式特性以及传统上由函数式语言更频繁提供的许多特性，以尽可能避免对象和对象引用的突变，并且即使在小规模下也能轻松保持模块化，例如，将函数作为策略模式的轻量级替代品。与函数式编程典型的做法一样，软件被分为大部分没有副作用的代码和产生副作用的代码，副作用尽可能对代码的其他部分保持透明；这确保了代码的大部分不受副作用带来的不利影响，例如局部可理解性和模块化组合性。





## 为什么要进行对象函数式编程？

与面向对象编程相比，对象通常是不可变的，至少从外部来看；方法通常进行计算但不会引起可见的后果。与函数式编程相比，函数较少作用于被动数据结构，而更频繁地作为属于对象或对象类型的方法，能够访问其私有数据和行为。

为实现关键结果（例如在屏幕上显示数据），会采用适当的机制；这些机制可能采取多种形式。

编程并非以“任意”的方式实现所需行为。软件的创建和改进应当高效，且结果应当高质量。面向对象编程和函数式编程以各自独特的方式协助实现这一目标。

一方面，这种方法培养了积极的特性，例如局部可理解性和模块可组合性。另一方面，其典型的命令式侧重阻碍了这些积极特性。此外，可变对象在并行环境中不易安全使用，纯粹的面向对象编程对于小型应用有时也过于繁琐。相比之下，函数式方法以其轻量级特性及其对副作用的限制和隔离而著称。

函数式方法在组织软件系统、抽象数据和消除不必要的依赖方面提供的工具较少。相比之下，面向对象方法通过其关联对象和属性提供了有效的解决方案。

因此，一种策略的优势是另一种策略的劣势。结合两种策略可以发挥各自的优势并弥补各自的不足。我们可以同时获得两者的潜在好处，而没有它们的缺点。这一承诺得以实现的程度也取决于所使用的语言。

## Objective-C 函数式编程

这是所谓的 Objective-C：

```
@interface NSArray (Map)
DefineMethod(map, id (^)(id), NSArray*) ;
DefineMethod(reduce, id (^)(id), NSArray*) ;
@end
```

```
@interface NSString (Funcs)
DefineProperty(uppercaseString, NSString*) ;
DefineMethod(plus, NSString*, NSString*) ;
@end
```

```
int main()
{
Print(@[@"foo", @"bar", @"baz"].map(NSString.uppercaseString));
// -> ( FOO, BAR, BAZ )
Print(@"Hello"_plus(@" I Miss you"));
// -> Hello I Miss you
Print(@[@"foo", @"bar", @"baz"].reduce(NSString.
// -> foobarbaz
InstanceProperty massUppercaser = NSArray.map(NSString.uppercaseString) ;
Print(massUppercaser(@[@"abc",@"def"])) ;
// -> ( ABC, DEF )
InstanceProperty exclaimate = NSString.plus(@"!") ;
Print(@[@"quick", @" to batmobile"].map(NSString.uppercaseString).map(exclaimate).reduce(NSString.
// -> QUICK! TO THE BATMOBILE!
}
```

它确实可以编译和运行。方法 NSArray.map、NSArray.reduce 和 NSString.plus 是作为标准 Objective-C 方法实现的：

```
@implementation NSString (Plus)
- (NSString*) plus: (NSString*) string
{
return [self stringByAppendingString:string] ;
}
@end
```

基本概念是构建不同的无参数方法（例如 -[NSString plus] 而不是 -[NSString plus:]），这些方法返回一个块，该块接受一个参数，该参数用作真实方法的参数。如果我们需要重新阅读那句话也没关系，但这并不困难。

为每个方法构建块包装器实现会很繁琐。借助 resolveInstanceMethod，Objective-C 运行时允许我们按需添加方法。这几乎出奇地简单。

重点就在这里。这个 hack 很可能充满了问题，因此不要将其用于任何重要事情。

在过程中我们的一些随机想法：

### 关于函数式编程

exclaimate = NSString.stringPlus(@"!!"); 是函数式编程中 NSString.plus 函数的偏函数应用。它生成一个少一个参数的新函数。（这是指柯里化还是偏函数应用？我们不确定；我的印象是，对于两个或更少参数的函数，两者是一样的。）

我们在函数式编程方面是新手。这些块属性很可能被称为幺半群。

### 关于 ObjC 运行时

在 Objective-C 中，要在运行时添加类方法，有必要向元类添加实例方法。类方法是类的元类的实例方法。

同样，resolveClassMethod 大部分情况下可以被忽略。当 resolveClassMethod 失败时，运行时会运行元类的 resolveInstanceMethod。

因为我关心自己的心理健康，我们只包含了对象（id）参数和返回类型的支持。使用 NSInvocation 和 va args，我们开始尝试具有多个参数的方法，但事情变得难以控制。

因为 YOLO，我们正在进行方法交换。[NSObject resolveInstanceMethod]。这很强大；它可比于修改语言的分发机制。

Clang 支持用于属性和无参数方法签名的点表示法，包括类方法。类方法可以替换 [Class method]。但是，它们不支持自动补全。

因为我们关心个人福祉，我们只包含了对象（id）参数和返回类型的支持。使用 NSInvocation 和 va args，我们已经开始尝试参数大于 1 的方法，但事情变得难以控制。

### 关于 Objective-C 和语言设计

我之前说过 Objective-C 相当灵活。总的来说，它不会过多抱怨：动态语言主导一切。一如既往，最不有趣的方面是愚蠢的块语法。

使用一种与其创建目的完全不同的编码风格的编程语言很有趣。但是，如果你检查 20 世纪 90 年代中期的 Objective-C 源文件并将其与现代 UIKit 进行比较，你会发现它们不是同一种语言。在旧式 ObjC 中，id 类型被推断用于参数和返回类型（它仍然有效），方法通常返回 self 而不是 void。¹

在 Objective-C 社区中，高阶消息传递并非新概念。当然，有 KVC 集合操作符，例如 [items valueForKeyPath:@"@sum.price"]；NSInvocation 的存在本身就表明语言维护者长期以来一直对这一领域感兴趣。

在 UIKit 和 stackoverflow 之前，cocoaedev.com 上有这个页面：http://cocoadev.com/HigherOrderMessaging。

我们想知道，如果以函数式编程为重新设计 Cocoa Target-Action 范式，它会是什么样子。最后的考虑是，我们将块方法实现为只读属性。如果方法属性是可读写的呢？在运行时，我们可能会为整个类或特定实例编写 NSString.plus = <something else>。

## 编写 Objective-C 代码

如果我们从未为 iOS 或 Mac OS X 开发过，就必须熟悉 Objective-C，这是主要的编程语言。Objective-C 不是一种难学的编程语言，一旦熟悉它，我们就会认识到它的美。Objective-C 编程语言允许复杂的面向对象编程。它通过添加类和方法定义的语法来扩展传统的 ANSI C 编程语言。此外，它鼓励类和接口的动态扩展，任何类都可以采用。

如果我们熟悉 ANSI C，下面的材料应该能帮助你学习 Objective-C 的基本语法。如果我们用其他面向对象语言编写过代码，我们会发现 Objective-C 支持许多传统的面向对象原则，如封装、继承和多态。

《Objective-C 编程语言》全面解释了 Objective-C 语言。

Objective-C 语言是 C 编程语言的超集。

Objective-C 编程语言定义了建立类和方法、调用对象方法、动态扩展类以及开发特定于问题的编程接口的语法。作为 C 编程语言的超集，Objective-C 提供与 C 相同的语法。我们可以访问所有标准组件，包括基本类型（int、float 等）、结构体、函数、指针以及 if...else 和 for 表达式等控制流结构。此外，我们可以访问标准 C 库函数，例如 stdlib.h 和 stdio.h 中定义的函数。

Objective-C 通过以下语法和特性扩展了 ANSI C：

- 引入新类
- 类方法和实例方法
- 调用方法（称为消息传递）
- 声明属性（以及从中自动合成访问器方法）
- 静态和动态类型
- 块是封闭的代码部分，可以在任何时刻执行
- 作为基本语言扩展的协议和分类

如果我们目前不熟悉这些 Objective-C 特性，请不要担心。随着我们继续阅读这篇文章，你将了解更多关于它们的内容。如果我们是刚接触面向对象概念的过程式程序员，将对象视为带有相关方法的结构可能会有所帮助。这个概念与事实相去不远，尤其是关于运行时实现。

除了提供其他面向对象编程语言中大多数抽象和方法之外，Objective-C 还是一种高度动态的编程语言，这是其最重要的特性。它之所以是动态的，是因为它允许应用程序的行为在


当它运行时（即运行期间），而不是在应用程序开发时固定。因此，Objective-C 的动态特性使程序摆脱了编译和链接期间施加的限制；它将大部分符号解析责任推迟到用户控制的运行时。

## 类和对象

与大多数其他面向对象编程语言一样，Objective-C 类支持数据封装，并指定对该数据执行的操作。对象是类在运行时的实例。它持有其类中指定的实例变量的副本以及指向类方法的指针。对象通过称为分配和初始化的两步方法创建。

Objective-C 中类的定义涉及两个独立组件：接口和实现。接口部分包含类声明并指定类的公共接口。与 C 语言一样，我们创建头文件和源文件以将公共声明与实现细节分开。（如果其他声明是编程接口的一部分但旨在私有，则将其包含在实现文件中。）这些文件的文件扩展名在下表中提及。

| 扩展名 | 源文件类型 |
|---|---|
| .h | 带有头部的文件。头文件包含类、类型、函数和常量的声明。 |
| .m | 用于实现的文件。此扩展名指示文件同时包含 Objective-C 和 C 代码。它也称为源文件。 |
| .mm | 用于实现的文件。此扩展名允许将 C++ 代码包含在 Objective-C 和 C 代码实现文件中。仅当我们的 Objective-C 代码引用 C++ 类或功能时才使用此扩展名。 |

在源代码中包含头文件时，将 #import 指令作为头文件或源文件的第一行之一；#import 指令类似于 C 语言的 #include 指令，但它确保同一文件永远不会被包含多次。如果需要导入框架的大部分或所有头文件，请在 Objective-C 中导入与框架同名的伞形头文件。以下是导入（虚构的）Gizmo 框架头文件的语法：

```
#import <Gizmo/Gizmo.h>
```

下面显示了在 Objective-C 中声明名为 MyClass 且继承自基类（或根类）NSObject 的类的语法。（根类是所有其他类直接或间接派生的类。）@interface 编译器指令开始类定义，并以 @end 指令结束。父类名称位于类名称之后（并用冒号分隔）。Objective-C 中的类只能有一个父类。

![](img/71198cb7d44aaff73322e67f971b537e_204_0.png)

成员和方法的声明。

属性和方法的声明写在 @interface 和 @end 之间。这些声明提供了类的公共接口。（“声明的属性和访问器方法”描述了声明的属性。每个属性和方法声明后都使用分号。将与类公共接口相关的任何自定义方法、常量或数据类型的声明放置在 @interface...@end 块之外。）

类实现也适用类似语法。它以 @implementation 指令开头，后跟类名，并以 @end 指令结束。方法实现位于中间。（函数实现不应放置在 @implementation...@end 块内。）始终将接口文件作为实现中的初始代码行之一导入。

```
#import "MyClass.h"

@implementation MyClass
- (id) initWithString: (NSString *)aName
{
    // here the code goes
}
+ (MyClass *)myClassWithString:(NSString *)aName
{
    // here the code goes
}
@end
```

Objective-C 为持有对象的变量提供动态类型和静态类型。对于静态类型变量，类名包含在变量类型声明中。相反，动态类型变量使用对象的类型 id。在某些情况下，会使用动态类型变量。动态类型变量用于集合对象（例如数组，其中包含对象的准确类型不确定）。此类变量为 Objective-C 编程提供了更高的动态性和灵活性。

此示例显示静态类型和动态类型的变量声明：

```
MyClass *myObject1; // Static-typing
id myObject2; // Dynamic-typing
NSString *user_Name; // From our First iOS App (static typing)
```

初始声明带有一个星号（*）。Objective-C 中的对象引用必须始终是指针。如果此标准不完全合理，请不要担心。我们不必成为指针专家就可以开始 Objective-C 编程。只需记住在静态类型对象声明的变量名前插入一个星号。id 类型隐含一个指针。

## 方法和通信

如果我们刚接触面向对象编程，将方法视为对象特定的函数可能会有所帮助。我们通过向对象发送消息（或对对象进行消息传递）来调用其方法。在 Objective-C 中，有两种方法：实例方法和类方法。

执行限于类特定实例的方法是实例方法。换句话说，在使用实例方法之前，必须先构建类的实例。实例方法是最常见的方法类型。

类方法的执行限于该方法所属的类。对象实例不需要是消息的接收者。

方法声明包括方法类型标识符、返回类型、一个或多个签名关键字以及参数类型和名称的信息。以下是 insertObject:atIndex: 实例方法的声明。

![](img/71198cb7d44aaff73322e67f971b537e_206_0.png)

对象的声明。

实例方法声明前有一个减号（-），而类方法由加号（+）表示。标题为“类方法”的部分更详细地描述了类方法。

方法的实际名称（insertObject:atIndex:）是所有签名关键字（包括冒号）的连接。冒号字符表示存在参数。在前面的插图中，该方法接受两个参数。如果方法没有参数，则省略第一个也是唯一的签名关键字后面的冒号。

调用方法时，会向实现该方法的对象发送消息。（虽然“发送消息”通常用作“调用方法”的同义词，但实际发送由 Objective-C 运行时执行。）消息包含方法名称和所需的参数信息（正确符合类型）。发送到对象的所有消息都会动态调度，从而使 Objective-C 类的多态行为成为可能。（多态是指各种对象类型响应同一消息的能力。）偶尔，被调用的方法由接收对象类的超类实现。

为了让运行时调度消息，需要消息表达式。消息表达式将消息（以及任何必要参数）括在方括号（[]）中，并且在最左侧方括号内部紧跟着接收消息的对象。例如，以下语法用于向 myArray 变量持有的对象发送 insertObject:atIndex: 消息：

```
[myArray insertObject:anObject atIndex:0];
```

为了避免声明多个局部变量来存储中间结果，我们可以在 Objective-C 中嵌套消息表达式。每个表达式的返回值用作参数或另一条消息的接收对象。例如，为了检索值，我们可以将前一个示例中使用的任何变量替换为消息。因此，如果我们有另一个名为 myAppObject 的对象，其中包含用于访问数组对象和要插入到数组中的对象的方法，则可以将前一个示例写成如下形式：

```
[[myAppObject theArray] insertObject:[myAppObject objectToInsert] atIndex:0];
```

为了调用访问器方法，Objective-C 还支持点语法。访问器方法获取和设置对象的状态，这对于封装（所有对象的基本方面）至关重要。对象隐藏或封装其状态，并为所有实例提供访问该数据的标准接口。我们可以使用点语法重写前一个示例，如下所示：

```
[myAppObject.theArray insertObject:myAppObject.objectToInsert atIndex:0];
```

对于赋值，我们也可以使用点语法：

```
myAppObject.theArray = aNewArray;
```

这只是另一种表达 [myAppObject setTheArray: aNewArray;] 的方式。动态类型对象（类型为 id 的对象）的引用不用于点语法表达式。

我们已经在第一个 iOS 应用中使用点语法来赋值给变量：

```
self.user_Name = self.textField.text;
```


## 类方法

尽管前面的示例向类的实例发送消息，但也可以向类本身发送消息。（类是类型为 Class 的运行时生成对象。）与类通信时，您指定的方法必须是类方法，而不是实例方法。C++ 中的类方法可比作静态类方法。

类方法常被用作工厂方法，用于创建新的类实例或访问与类关联的共享信息。类方法声明的语法与实例方法相同，只是方法类型标识符前面是加号（+）而不是减号（-）。

以下是将类方法用作类工厂方法的示例。在此示例中，array 方法是 NSArray 和 NSMutableArray 类上的一个类方法，用于分配、初始化并返回一个新的类实例。

```
NSMutableArray *myArray = nil; // nil is essentially
same as NULL

// Create new array and assign it to myArray variable.
myArray = [NSMutableArray array];
```

## 属性和访问器方法的声明

属性从广义上讲是对象封装或存储的某些数据。它可以是一个属性，也可以是与一个或多个其他对象的关系，例如名称或颜色。对象的类定义了一个接口，允许其对象的用户检索和修改封装属性的值。执行这些操作的方法称为访问器方法。

访问器方法分为两类，每类都必须遵循命名约定。返回属性值的“getter”访问器方法与属性同名。“setter”访问器方法的形式为 setPropertyName:，其中属性名称的首字母大写。正确命名的访问器方法对于多种 Cocoa 和 Cocoa Touch 框架技术至关重要，包括键值编码（KVC），这是一种通过属性名称间接访问对象属性的机制。

声明属性为 Objective-C 中访问器方法的声明和实现提供了记号上的便利。在我们的 First iOS App 中，user_Name 属性被声明为：

```
@property (nonatomic, copy) NSString *user_Name;
```

声明属性避免了为类中每个可访问属性实现 getter 和 setter 方法的需要。相反，我们使用属性声明来指示所需的行为。然后编译器可以根据该声明生成（或合成）真正的 getter 和 setter 方法。声明属性减少了我们必须编写的样板代码量，使代码更清晰且不易出错。要获取和设置对象状态的项目，请使用定义的属性或访问器方法。

在我们的类接口中，我们将属性声明与方法声明放在一起。公共属性在类头文件中声明，而私有属性在源文件的类扩展中声明。控制器对象（如委托和视图控制器）通常应具有私有属性。

@property 编译器指令用于基本属性声明，后跟类型信息和属性名称。自定义选项可以描述访问器方法的操作方式、属性是否为弱引用以及是否为只读。在 @property 指令之后，备选项位于括号中。

以下代码行演示了几个额外的属性声明：

```
@property (copy) MyModelObject *theObject; // Copy
object during assignment.
@property (readonly) NSView *rootView; // Declare
only getter method.
@property (weak) id delegate; // Declare
delegate as weak reference
```

编译器会自动合成声明的属性。当属性被合成时，它会为其生成访问器方法和一个“支持”该属性的私有实例变量。实例变量的名称与属性名称相同，但带有下划线前缀（_）。在对象初始化和释放的方法中，我们的 App 应该直接访问实例变量（而不是其属性）。

我们可以覆盖自动合成并显式合成属性，以给实例变量赋予新名称。在类实现中，使用 @synthesize 编译器指令指示编译器构建访问器方法和适当命名的实例变量。示例如下：

```
@synthesize enabled = _isEnabled;
```

此外，在声明属性时，我们可以为访问器方法指定自定义名称，这通常用于强制布尔属性的 getter 方法采用标准形式，如下所示：

```
@property (assign, getter=isEnabled) BOOL enabled; // Assign the new value, change name of getter method
```

## 块

Objective-C 中的块是一个对象，它封装了随时可能执行的工作单元或代码段。本质上，它们是匿名、可移植的函数，可以作为输入发送到方法和函数，或从方法和函数返回。块包含带类型的参数列表，并可能具有推断或声明的返回类型。此外，我们可以将块分配给变量，然后像调用函数一样调用它。

插入符号（^）在语法上用于表示块。块参数、返回值和主体（执行的代码）有其他众所周知的语法规范。下图说明了将块分配给变量的语法。

![](img/71198cb7d44aaff73322e67f971b537e_210_0.png)

块。

然后可以像访问函数一样访问块变量：

```
int result = myBlock(4); // result 28
```

块共享局部词法作用域信息。如果您实现一个方法，并且该方法指定了一个块，则该块可以访问该方法的局部变量和参数（包括栈变量）以及函数和全局变量，包括实例变量。如果使用 __block 修饰符定义变量，则其值会在块内被修改。只要块存在引用，即使块内的方法或函数已返回且其局部作用域已删除，局部变量仍会继续存在。

作为方法或函数的参数，块可以充当回调。当被调用时，方法或函数会执行一些工作，并在适当的时候通过块回调到发起它的代码，以寻求更多信息或获取特定于程序的行为。块使调用者能够在调用时提供回调代码。块不需要将必要数据封装在“上下文”结构中，而是从与宿主方法或函数相同的词法作用域收集数据。由于块代码不需要在单独的方法或函数中实现，因此实现代码可以简化并易于理解。

许多 Objective-C 框架方法使用块参数。例如，Foundation 框架的 NSNotificationCenter 类指定了带有块参数的以下函数：

```
- (id)addObserverForName:(NSString *)name object:(id)object queue:(NSOperationQueue *)queue usingBlock:(void (^)(NSNotification *note))block
```

此技术安装一个通知中心观察者（通知在“通过设计模式精简我们的 App”中讨论）。当发布指定名称的通知时，将调用块来处理它。

```
opQ = [[NSOperationQueue alloc] init];
[NSNotificationCenter defaultCenter] addObserverForName:@"CustomOperationCompleted"
object:nil queue:opQ
usingBlock:^(NSNotification *notif) {
// handle notification
}];
```

## 协议和分类

协议指定了任何类都可以实现的方法，即使这些类没有共享超类。协议方法创建与特定类无关的行为。协议仅指定其他类必须实现的接口。当您的类实现协议的方法时，它被认为符合该协议。

协议指定了一组方法，这些方法在对象之间形成契约，而无需它们成为特定类的实例。这个契约允许这些项目相互通信。一个对象想要通知另一个对象它正在经历的事件，或者它可能寻求关于这些事件的指导。

UIApplication 类实现了应用程序所需的功能。它不要求您子类化 UIApplication 来获取有关应用程序当前状态的基本消息，而是通过调用其分配的委托对象的特定方法来提供这些通知。实现 UIApplicationDelegate 协议方法的对象可以接收这些警报并做出适当响应。

在接口块中，您可以通过在类名后的尖括号（<...>）中括起协议名称，来指示您的类遵循或采用某个协议，该类名是我们的类继承的类。在我们的 First iOS App 中，您在以下代码行中采用了 UITextFieldDelegate 协议：

```
@interface HelloEveryoneViewController :
UIViewController <UITextFieldDelegate> {
```

我们不需要声明我们实现的协议方法。协议的声明类似于类接口，区别在于协议没有父类且没有实例变量（尽管它们可以声明属性）。以下是只有一个方法的基本协议声明：

```
@protocol MyProtocol
- (void)myProtocolMethod;
@end
```

为许多委托协议采用协议，只需实现该协议描述的技术即可。某些协议需要



用以明确表示你支持该协议，且协议可能包含必需和可选两种方式。

当我们开始浏览 Objective-C 框架的头文件时，会遇到类似这样的内容：

```
@interface NSDate (NSDateCreation)
```

这一行通过在括号中包围类别名称来定义一个类别，符合语法标准。类别是 Objective-C 语言特性，允许我们在不创建子类的情况下扩展类的接口。类别的方法成为类类型的一部分（在程序作用域内），并被该类的所有子类继承。我们可以向任何类实例（或其子类）发送消息以激活类别定义的方法。

类别用于在头文件中组织相似的方法声明。即使是不同的类别定义也被包含在单独的头文件中。这些策略贯穿于框架的头文件中，以保持清晰。

我们也可以使用类扩展（即匿名类别）来在实现（.m）文件中指定私有属性和方法。类扩展与类别之间唯一的区别是括号之间没有文本。以下是典型类扩展的示例：

```
@interface MyAppDelegate ()
@property (strong) MyDataObject *data;
@end
```

## 定义的类型和编码策略

Objective-C 中有几个单词不能用作变量名，因为它们被保留用于特定用途。这些词是带有 at 符号（@）前缀的编译器指令，例如 @interface 和 @end。其他受限短语包括指定类型及其关联的字面量。Objective-C 采用多种 ANSI C 中未包含的类型和字面量。在某些情况下，这些类型和字面量替代了它们的 ANSI C 等价物。下表列出了一些基本字面量类型及其各自允许的字面量。

| 类型 | 描述和字面量 |
| :--- | :--- |
| id | 动态对象的类型。对于动态类型和静态类型的对象，负字面量是 nil。 |
| Class | 动态类的类型。其负字面量是 Nil。 |
| SEL | 选择器的数据类型（typedef）；此数据类型在运行时反映方法签名。它的逆字面量是 NULL。 |
| BOOL | 布尔表达式。YES 和 NO 是字面量值。 |

这些指定的类型和字面量经常用于错误检查和控制流程序中。我们可以在程序的控制流语句中测试适当的字面量，以确定如何继续。例如：

```
NSDate *dateOfHire = [employee dateOfHire];
if (dateOfHire != nil) {
    // handle this
}
```

总而言之，如果表示雇佣日期的对象不是 nil；如果它是一个真实对象，那么推理将沿某条路径进行。以下是执行相同分支的快速技巧：

```
NSDate *dateOfHire = [employee dateOfHire];
if (dateOfHire) {
    // handle this
}
```

我们可以进一步精简这些代码行（假设我们不需要 dateOfHire 对象的引用）：

```
if ([employee dateOfHire]) {
    // handle this
}
```

我们以类似的方式处理布尔值。本示例中的 isEqual: 方法返回一个布尔值。

```
BOOL equal = [objectA isEqual:objectB];
if (equal == YES) {
    // handle this
}
```

同样地，缩短这段代码，就像检查 nil 是否存在或不存在的代码一样。

在 Objective-C 中，向 nil 发送消息没有负面后果。除了运行时返回 null（如果方法应返回对象）之外，没有其他后果。只要返回值是对象类型，发送给 nil 的消息的返回值就保证能正常工作。

self 和 super 也是 Objective-C 中的关键保留概念。第一个词 self 是一个局部变量，可以在消息实现中引用当前对象；它类似于 C++ 中的 this。保留术语 super 可以替代 self，但仅作为消息表达式的接收者。如果我们向 self 发送消息，运行时首先在当前对象的类中查找方法实现；如果找不到，则在其超类中查找。当向 super 发送消息时，运行时首先在超类中查找方法实现。self 和 super 大多用于传输消息。当 self 类实现要调用的方法时，我们向 self 发送消息。例如：

```
[self doSomeWork];
```

在点语法中，self 也称为由定义属性创建的访问器方法。例如：

```
NSString *theName = self.name;
```

向 super 发送的消息经常出现在从超类继承的方法的重写（重新实现）中。在这种情况下调用的方法与被重写的方法具有相同的签名。

## 创建 Video App

创建介绍性视频播放器 App 的代码。

### 设置 App 的音频行为

在应用级别，音频会话管理音频行为。进一步探索 AVAudioSession 类。

本示例将使用 AVAudioSessionCategoryPlayback。即使铃声/静音开关处于静音状态且屏幕已锁定，这也会播放音频。为保持简单，我们将此代码放在 App Delegate 中。

打开项目中的 App Delegate 实现文件（AppDelegate.m）。

向 didFinishLaunchingWithOptions 函数添加代码以设置音频会话类型。确保已导入 AVFoundation 框架。

需要以下代码来确保音频在预期时播放。如果不设置此代码，在使用静音按钮时将无法听到视频声音。

为简化示例，我们已将此代码放在 App delegate 中。

```
// AppDelegate.m
// Simple VideoPlayback

#import "AppDelegate.h"
#import <AVFoundation/AVFoundation.h>

@interface AppDelegate ()

@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for the customization after
    // application run

    NSError *categoryError = nil;
    BOOL success = [[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayback
                                                         error:&categoryError];

    if (!success)
    {
        NSLog(@"AppDelegate Debug - Error setting AVAudioSession category. Because of this in Objective-C, there may be no sound. '%@'", categoryError);
    }

    return YES;
}
```

```
- (void)applicationWillResignActive:(UIApplication *)application {
// Sent when the application is about to move in
// Objective-C from the active to an inactive state.
// This can occur for certain temporary interruptions
// (such as an incoming phone call or SMS message) or
// when the user quits the application and begins the
// transition to the background state.
// Use this method in Objective-C to pause ongoing
// tasks, disable timers, and throttle down OpenGL ES
// frame rates. Games should use this method in
// Objective-C to pause the game.
}
```

```
- (void)applicationDidEnterBackground:(UIApplication *)application {
// Use this method to release the shared resources,
// save user data, invalidate timers, and store enough
// application state information to restore your
// application to its current state in case it is
// terminated later.
// If our application supports background execution,
// this method is called instead of
// applicationWillTerminate: when a user quits.
}
```

```
- (void)applicationWillEnterForeground:(UIApplication *)application {
// Called as part of the transition from the
// background in Objective-C to the inactive state. We
// can undo many of the changes made on entering the
// background.
}
```

```
- (void)applicationDidBecomeActive:(UIApplication *)application {
// Restart any paused (or not yet started) tasks while
// the application was inactive. If the application in
// Objective-C was previously in the background, refresh
// the user interface optionally.
}
```



```objective-c
- (void)applicationWillTerminate:(UIApplication *)application {
// Called when application is about to terminate. Save data if appropriate. See also applicationDidEnterBackground:
}

@end
```

## 构建视图控制器类声明

在视图控制器类中包含 Brightcove SDK。

将 Brightcove Player SDK 头文件导入程序中。对于 Brightcove Player SDK，添加以下导入语句：

```
@import BrightcovePlayerSDK;
```

## 查看代码

视图控制器头文件现已完成。以下是完整代码：

```
// ViewController.h
// Simple VideoPlayback

#import <UIKit/UIKit.h>

@import BrightcovePlayerSDK;

@interface ViewController : UIViewController

@end
```

## 在 Objective-C 中构建视图控制器实现

在 Objective-C 中，要从 Brightcove 目录服务播放视频，请更新视图控制器实现。

## 自定义项目以反映我们的价值观

要访问我们的 Video Cloud 账户，请输入令牌和播放列表 ID 值。

此示例显示使用 Brightcove Playback API 返回的视频，这是从我们的 Video Cloud 库中检索材料的最新且推荐的 API。

在 #import 指令下方添加我们的值：

- 此行指定我们的 Brightcove Playback API 策略密钥。
- 此处定义我们的 Video Cloud 账户 ID。
- 指定 Video Cloud 视频 ID。

```
// ** Customize these values with our own account
information **
static NSString * const kViewControllerPlaybackServicePolicyKey = @"our policy key";
static NSString * const kViewControllerAccountID = @"our account id";
static NSString * const kViewControllerVideoID = @"our video id";
```

## 声明属性

将以下类声明添加到 ViewController 接口部分：

- 向 UI 添加 Brightcove 委托。这使我们的 App 能够响应视频播放事件。
- BCOVPlaybackService 类定义用于异步从 Playback API 获取数据的方法。
- BCOVPlaybackController 类定义用于控制播放功能的方法。
- 定义 Brightcove UI 控制器的播放器视图。
- 此属性定义视频容器视图。

```
@interface ViewController ()
<BCOVPlaybackControllerDelegate>

@property (nonatomic, strong) BCOVPlaybackService *playbackService;
@property (nonatomic, strong) id<BCOVPlaybackController> playbackController;
@property (nonatomic) BCOVUIPlayerView *playerView;
@property (nonatomic, weak) IBOutlet UIView *videoContainer;

@end
```

## 定义初始化方法

在 ViewController 实现部分，编写一个调用下一步中定义的 setup 方法的 init 函数。

```
@implementation ViewController
#pragma mark the Setup Methods
- (instancetype)initWithCoder:(NSCoder *)coder
{
    self = [super initWithCoder:coder];
    if (self)
    {
        [self setup];
    }
    return self;
}
```

## 设置播放器

- 在 init 函数下方创建一个 setup 函数，当 App 加载时调用。
- 使用共享管理器创建播放控制器。Objective-C 中的 BCOVPlayerSDKManager 类是一个单例，允许我们构建其他 SDK 相关对象。
- 可选：如果我们重写 BCOVViewController 类或不使用 Brightcove 播放器和播放服务或目录，则必须将我们的 Video Cloud 账户 ID 传输到 Video Cloud Analytics。现在可以在 Video Cloud Analytics 中访问此 App 的数据。

```
- (void)setup
{
    _playbackController = [BCOVPlayerSDKManager.sharedManager createPlaybackController];
    _playbackController.analytics.account = kViewControllerAccountID; // this is Optional
    _playbackController.delegate = self;
    _playbackController.autoAdvance = YES;
    _playbackController.autoPlay = YES;

    _playbackService = [[BCOVPlaybackService alloc] initWithAccountID:kViewControllerAccountID policyKey:kViewControllerPlaybackServicePolicyKey];
}
```

## 配置播放器

在 viewDidLoad 函数中执行以下操作：

- 使用常规 VOD 结构，创建并配置 Brightcove 播放器控件。
- 将播放器视图作为子视图添加到主视图中。
- 关闭自动调整大小掩码。
- 要为播放器视图建立动态约束，请使用 Auto Layout。
- 将播放器视图分配给关联的全局变量。
- 将播放器视图链接到播放控制器。
- 此方法调用 requestContentFromPlaybackService 函数，我们将在下一步中编写该函数。

```
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading view, typically from nib.

    // Setup our player view. Create with a standard VOD layout in Objective-C.
    BCOVUIPlayerView *playerView = [[BCOVUIPlayerView alloc]
    initWithPlaybackController:self.playbackController
    options:nil controlsView:[BCOVPUIBasicControlView basicControlViewWithVODLayout] ];

    [_videoContainer addSubview:playerView];
    playerView.translatesAutoresizingMaskIntoConstraints = NO;

    [NSLayoutConstraint activateConstraints:@[
        [playerView.topAnchor constraintEqualToAnchor:_videoContainer.topAnchor],
        [playerView.rightAnchor constraintEqualToAnchor:_videoContainer.rightAnchor],
        [playerView.leftAnchor constraintEqualToAnchor:_videoContainer.leftAnchor],
        [playerView.bottomAnchor constraintEqualToAnchor:_videoContainer.bottomAnchor],
    ]];
    _playerView = playerView;

    // Associate playerView with playback controller.
    _playerView.playbackController = _playbackController;

    [self requestContentFromPlaybackService];
}
```

## 使用 Brightcove 库请求材料

要播放视频内容，必须先从我们的 Video Cloud 集合中请求视频。

在 viewDidLoad 函数下方创建一个名为 requestContentFromPlaybackService 的方法，如下所示：

```
- (void)requestContentFromPlaybackService
{
    [self.playbackService findVideoWithVideoID:kViewControllerVideoID parameters:nil completion:^(BCOVVideo *video, NSDictionary *jsonResponse, NSError *error) {
        if (video)
        {
            [self.playbackController setVideos:@[ video ]];
        }
        else
        {
            NSLog(@"ViewController Debug - The Error retrieving video: '%@'", error);
        }
    }];
}
```

## 查看代码

视图控制器的实现现已完成。以下是完整代码：

```
// ViewController.m
// Simple-Video-Playback

#import "ViewController.h"

// ** Customize these values with our own account
// information **
static NSString * const kViewControllerPlaybackServicePolicyKey = @"our policy key";
static NSString * const kViewControllerAccountID = @"our account id";
static NSString * const kViewControllerVideoID = @"our video id";

@interface ViewController ()
<BCOVPlaybackControllerDelegate>

@property (nonatomic, strong) BCOVPlaybackService *playbackService;
@property (nonatomic, strong) id<BCOVPlaybackController> playbackController;
@property (nonatomic) BCOVUIPlayerView *playerView;
@property (nonatomic, weak) IBOutlet UIView *videoContainer;

@end

@implementation ViewController

#pragma mark Setup Methods

- (instancetype)initWithCoder:(NSCoder *)coder
{
    self = [super initWithCoder:coder];
    if (self)
    {
        [self setup];
    }
    return self;
}

- (void)setup
{
    _playbackController = [BCOVPlayerSDKManager.sharedManager createPlaybackController];

    _playbackController.analytics.account = kViewControllerAccountID; // this is optional

    _playbackController.delegate = self;
    _playbackController.autoAdvance = YES;
    _playbackController.autoPlay = YES;

    _playbackService = [[BCOVPlaybackService alloc] initWithAccountID:kViewControllerAccountID policyKey:kViewControllerPlaybackServicePolicyKey];
}

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading view, typically from nib.

    // Set up our player view. Create with a standard VOD layout.
    BCOVUIPlayerView *playerView = [[BCOVUIPlayerView alloc] initWithPlaybackController:self.playbackController options:nil controlsView:[BCOVPUIBasicControlView basicControlViewWithVODLayout] ];

    [_videoContainer addSubview:playerView];
    playerView.translatesAutoresizingMaskIntoConstraints = NO;
    [NSLayoutConstraint activateConstraints:@[
    [playerView.topAnchor constraintEqualToAnchor:_videoContainer.topAnchor],
    [playerView.rightAnchor constraintEqualToAnchor:_videoContainer.rightAnchor],
    [playerView.leftAnchor constraintEqualToAnchor:_videoContainer.leftAnchor],
```


```
[playerView.bottomAnchor constraintEqualToAnchor:_videoContainer.bottomAnchor],
];
_playerView = playerView;
// Associate playerView with playback controller.
_playerView.playbackController = _playbackController;
[self requestContentFromPlaybackService];
}
- (void)requestContentFromPlaybackService
{
[self.playbackService findVideoWithVideoID:kViewControllerVideoID
parameters:nil completion:^(BOVVideo *video, NSDictionary *jsonResponse, NSError *error) {
if (video)
{
[self.playbackController setVideos:@[ video]
]];
}
else
{
NSLog(@"ViewController Debug - The Error retrieving video: '%@'", error);
}
}];
}
@end
```

在本章中，我们介绍了使用 Objective-C 编写方法的函数式编程以及项目示例。

## 注意

- 1. Objective-C 中的函数式编程

## 参考文献

- 1. Objective-C 中的函数式编程 - https://bou.io/FunctionalProgrammingInObjectiveC.html，于 2022 年 5 月 11 日访问。
- 2. Objective-C 函数 – https://www.tutorialspoint.com/objective_c/objective_c_functions.htm，于 2022 年 5 月 11 日访问。
- 3. Objective-C 中的高阶函数 – https://betterprogramming.pub/higher-order-functions-in-objective-c-850f6c9-0de30，于 2022 年 5 月 11 日访问。
- 4. Objective-C 中的函数 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi-tauc2Pt6AhUCrmWGHVNQDuUQFnoECAoQAQ&url=https%3A%2F%2Fblog.genius.com%2F2Functions-in-objective-c-128214552318&usg=AOvVaw3v5peIGVc4xkYk3WfGAs，于 2022 年 5 月 11 日访问。
- 5. Scala 中对象函数式编程的精髓与实际潜力 – https://blog.codecentric.de/en/essence-of-object-functional-programming-practical-potential-of-scala-...-text=Objective%2DFunctional%20programming%20is%20a%20programming%20paradigm%20that%20treats%20computation%20as%20the%20evaluation%20of%20mathematical%20functions%20and%20avoids%20changing-state%20and%20mutable%20data.，于 2022 年 5 月 12 日访问。
- 6. 面向对象函数式编程 – https://academy.realm.io/posts/altconf-saul-mora-object-oriented-functional-programming/，于 2022 年 5 月 12 日访问。
- 7. 函数式编程与面向对象编程的区别 – https://www.geeksforgeeks.org/difference-between-functional-programming-and-object-oriented-programming/，于 2022 年 5 月 12 日访问。
- 8. Objective-C 中的函数式编程 – https://bou.io/Functional-ProgrammingInObjective-C.html，于 2022 年 5 月 12 日访问。
- 9. 编写 Objective-C 代码 – https://developer.apple.com/library/archive/referenceLibrary/GettingStarted/RoadMapiOS-Legacy/chapters/WriteObjective-CCode/WriteObjective-CCode/WriteObjective-CCode.html#:~:text=Objective%2DC%20is%20a%20superset%20of%20the%20C%20language,text=As%20a%20superset%20of%20the...else%20and%20for%20statements，于 2022 年 5 月 12 日访问。
- 10. Objective-C 基本语法 – https://www.tutorialspoint.com/objective_c/objective_c-basic_syntax.htm，于 2022 年 5 月 12 日访问。
- 11. Objective-C Hello World 教程 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjwteIzf76AhWBXmwGHHTfsAgEQFnoECA8QAQ&url=https%3A%2F%2Fwww.digitalocean.com%2Fcommunity%2Ftutorials%2Fobjective-c-hello-world-tutorial&usg=AOvVaw37baZCTgzhSGFmBvI7pZ_t，于 2022 年 5 月 12 日访问。
- 12. Objective-C 编程：创建你的第一个程序 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjuteIzf76AhWBXmwGHHTfsAgEQFnoECBIQAQ&url=https%3A%2F%2Fwww.informit.com%2Farticles%2Farticle.aspx%3Fp%3D32159356&usg=AOvVaw1aEkGSXL0UdgeIHHQ3IZ，于 2022 年 5 月 12 日访问。
- 13. 编写 Objective-C 代码 – https://developer.apple.com/library/archive/reference/GettingStarted/RoadMapiOS-Legacy/chapters/WriteObjective-CCode/WriteObjective-CCode/WriteObjective-CCode.html，于 2022 年 5 月 12 日访问。

# 代码管理

## 本章内容

- 框架
- 内存管理
- 系统设计

在上一章中，我们介绍了函数式编程，在本章中，我们将讨论代码管理及其相关示例。

为程序使用的每个对象分配内存。当对象不再需要时，必须释放它，以便我们的应用程序尽可能有效地利用内存。为了防止内存泄漏和对不存在对象的引用，理解 Objective-C 的内存管理环境至关重要。

与 C# 不同，Objective-C 不采用垃圾回收。相反，它采用引用计数环境来监控对象实例的数量。只要对象存在至少一个引用，Objective-C 运行时就保证该对象位于内存中。尽管如此，如果不再有对该对象的引用，运行时被允许释放它并将内存用于其他用途。如果我们尝试在对象释放后访问它，您的应用程序可能会崩溃。

在 Objective-C 中，有两种互不兼容的管理对象引用的方法：

- 发送消息以手动增加或减少对象的引用数量。
- 允许 Xcode 4.2（及更高版本）中的新自动引用计数（ARC）机制为您完成这项工作。

尽管 ARC 是新程序中管理内存的推荐方法，但了解底层发生的情况仍然至关重要。本章的第一部分演示了如何手动跟踪对象引用，随后讨论了 ARC 的实际影响。

从概念上讲，框架只是模块化编译代码的一种机制。框架是在公司内外共享可重用代码的最佳方法。它们使维护库依赖项比管理二进制包和全局头文件更简单。

框架是一种特定的 macOS 包（macOS 包本质上只是文件），供开发者使用。通常，框架包包括开发资源（通常是静态构建的库和接口头文件），但也可能包括图形、故事板、xib 和属性列表文件。

编译器可以从框架中提取已构建的二进制文件，并在构建或运行时将其链接。Finder 将带有 .framework 扩展名的包显示为普通文件夹，以便开发者轻松查看。

由于这些独特特性，框架包需要精确的目录布局和文件放置才能成功运行，尤其是对于其最常见的用途——二进制代码分发。

## 为什么必须执行此操作？

我们希望设计框架有几个原因，而必须这样做也有几个原因。框架是我们和开发者向业务外提供已构建库的理想方法。它们还可以使大型应用程序的结构更易于维护，因为我们可以将应用程序分为多个目标并单独管理每个项目。从根本上说，框架存在的原因有三个基本原因：

- 模块化：移除和替换源代码的独立部分，而无需担心奇怪的编译器错误或链接器问题。处理代码库的离散部分。
- 重用：将相关进程分组，以便在我们的应用程序或应用程序之间重用。
- 封装：开发代码库的部分，使其完全独立且无干扰。

我们可能已经熟悉这些概念。然而，由于建立框架的复杂性，许多人避免这样做。但是，如果我们设计的 iOS 应用程序比最基本的应用程序更复杂，应该考虑使用框架。

## 框架的结构

构建和打包框架包有多种方法，我们的决定应基于如何看待框架在生产中的使用。如果我们以前从未做过类似的事情，在继续之前最好先熟悉 Apple 关于框架包的说明。通常，结构包括以下内容：

- 二进制代码编译：构建良好的框架应针对各种处理器架构拥有众多二进制文件。
- 接口头文件：由于这是 Objective-C，我们需要为框架中的每个类提供头文件。
- 不同资源：有时，框架用于分发其他资源。总有更好的方法来共享属于我们代码的资源，例如专用资源包。因此，我们不建议这样做。

## 静态和动态框架

框架分为两种类型：静态和动态。两者的区别正如其名：静态框架在构建阶段连接，而动态框架在编译阶段链接。





Apple 的框架均为动态链接，而你的框架可能是动态链接也可能是静态链接。在 iOS 8 之前，框架的动态链接仅在 macOS 上受支持；不过，现在 iOS 也支持了。

静态框架可能会增加应用的磁盘大小和构建时间，因为完整的二进制文件在构建期间被传输和链接。动态框架仅在构建时使用框架的必要部分，并在运行时执行链接，这可能会增加 App 的启动时间，但会减小其总磁盘大小。

动态框架的另一个好处是，无需重建应用即可更新框架，因为链接在每次启动时都会发生。

动态框架无疑是更现代的方法，但使用静态框架也有充分的理由，特别是对于在企业外部分发的代码。

## 处理器架构与切片

通常，框架的二进制文件包含针对各种处理器架构定制的多份相同代码副本。这些部分被称为切片，因为它们被合并到单个二进制文件中。要构建合适的框架，我们必须为要支持的 iOS 设备所使用的每个 ARM 指令集版本包含切片，以及为 iPhone 模拟器使用的特定 x86 版本 iOS 包含一个切片。

## 开发动态结构

使用 Xcode 创建动态框架远没有我们想象的那么复杂。在本示例中，我们将创建 ExampleKit 框架，其中包含 EKObject 数据结构和 EKSession 处理对象。我们可以在此位置找到这两个类，但目前不应与它们交互。

首先创建一个新的 Xcode 项目。选择“Cocoa Touch Framework”并将项目命名为 ExampleKit。为我们的项目创建 git 仓库是个好主意。

## 设置我们的项目

在继续之前，让我们先看看 Apple 的模板目前为我们提供了什么。

- 我们已经有一个带有导入公共头文件的明确说明的伞头文件。
- 所有必需的构建阶段目前均已就位。
- 将代码签名设置为“不进行代码签名。”

正如我们在构建静态框架时将看到的，这些都是有益的特性。Apple 已经为我们完成了大部分艰巨的任务。我们只需指定部署目标，即我们想要支持的最低 iOS 版本。

## 开发我们的代码

如果我们之前创建过 iOS App 目标，可能熟悉“目标成员资格”。我们知道资源包含在 App 的“复制资源”构建阶段中，实现文件必须包含在“编译源文件”构建阶段中，而头文件通常不在 App 的构建阶段中指定。

将这两个类添加到项目中，并确保它们已被复制到源目录。完成后，确保两个 .m 文件是我们框架“ExampleKit”目标的成员。

头文件也是构建过程的一部分，在构建框架时必须是目标成员。我们可能之前看到过，目标成员资格选项在 .h 文件的文件检查器中可用。将它们作为目标的其他成员添加。

## 访问控制

当我们将头文件上传到目标时，还会看到一个访问控制选择器。确保两个头文件都设置为“公共”，而不是“项目”或“私有”。

这些名称有些误导；所有头文件都将对我们的客户可访问并在访达中可搜索，但头文件必须明确设置为公共才能导入到伞头文件中。一般来说，我们应该将客户应使用的头文件放在“公共”中，将特定于我们库实现的头文件放在“项目”和“私有”中。它们并非隐藏，但不会出现在代码补全中，不会在我们的伞头文件中导入，并且通常被认为不在框架外部使用。（这是 Swift 允许而 Objective-C 不允许的——真正的文件和项目隐私。）

## 伞头文件

关于伞头文件，我们必须返回并使我们新创建的类接口可见。这样它们就可以用一行语句导入。在 ExampleKit.h 文件中，按如下方式导入它们：

```
#import <ExampleKit/EKObject.h>
#import <ExampleKit/EKSession.h>
```

## 通用支持

我们使用的是专门用于开发动态框架的 Xcode 模板，因此大部分设置已完成。在继续之前，请编译一次代码以确保一切正常。

还记得我们讨论过切片的事情吗？Xcode 只会为指定平台及其相关切片构建我们的框架。因此，如果我们为 iPhone 模拟器开发，将获得带有 x86 切片但没有 ARM 切片的框架。如果我们为 iPhone 开发，将获得带有 ARM 切片的框架。但是，不包括模拟器支持。

我们需要构建一个脚本，它针对 *两个* 平台和 '*所有*' 可行切片进行编译，合并各自生成的二进制文件，并使用两个单平台构建中的其中一个结构生成框架。

```
set -e
set +u

if [ [ $SCRIPT_RUNNING ]]
then
exit 0
fi
set -u
export SCRIPT_RUNNING=1

## Environment Variables
TARGET_NAME=${PROJECT_NAME}
OUTPUT_DIR=${PROJECT_DIR}/Release

## Encapsulate the Xcode Build Process
function build_dynamic_framework {
xcrun xcodebuild -project "${PROJECT_FILE_PATH}" \
-target "${PROJECT_NAME}" \
-configuration "${CONFIGURATION}" \
-sdk "${1}" \
ONLY_ACTIVE_ARCH=NO \
BUILD_DIR="${BUILD_DIR}" \
OBJROOT="${OBJROOT}" \
BUILD_ROOT="${BUILD_ROOT}" \
SYMROOT="${SYMROOT}" $ACTION
}
```

```
## Encapsulate the Lipo
function merge_binaries {
    xcrun lipo -create "${1}" "${2}" -output "${3}"
}
```

```
### 1 - Get SDK to determine platform (iphoneos or iphonesimulator)
if [ [ "${SDK_NAME}" == *([A-Za-z]+) ] ]; then
SDK_PLATFORM=${BASH_REMATCH[1]}
else
echo "Could not find platform name from SDK_NAME:
${SDK_NAME}"
exit 1
fi
```

```
### 2 - Get the Opposite Platform (iphonesimulator --> iphoneos, iphoneos --> iphonesimulator)
if [ "${SDK_PLATFORM}" == "iphoneos" ]; then
OTHER_PLATFORM=iphonesimulator
else
OTHER_PLATFORM=iphoneos
fi
```

```
### 3 - Get build directories
CURRENT_DIR=${BUILD_DIR}/${CONFIGURATION}-${SDK_PLATFORM}
OTHER_DIR=${BUILD_DIR}/${CONFIGURATION}-${OTHER_PLATFORM}
```

```
### 4 - Build the Opposite Platform
build_dynamic_framework "${OTHER_PLATFORM}"
```

```
### 5 - Copy Framework Structure
rm -rf "${OUTPUT_DIR}"
mkdir -p "${OUTPUT_DIR}"
cp -r "${BUILD_DIR}/${CONFIGURATION}/${SDK_PLATFORM}/${PROJECT_NAME}.framework" "${OUTPUT_DIR}/${PROJECT_NAME}.framework"
```

```
### 6 - Merge Into /Release
merge_binaries "${CURRENT_DIR}/${PROJECT_NAME}.framework/${PROJECT_NAME}.framework/${PROJECT_NAME}" "${OTHER_DIR}/${PROJECT_NAME}.framework/${PROJECT_NAME}" "${OUTPUT_DIR}/${PROJECT_NAME}.framework/${PROJECT_NAME}"
```

与其简单地天真地复制粘贴此脚本，不如确保我们理解其目的。您可能需要为未来的 Xcode 版本和我们项目的特定设置调整它。将脚本作为单独的文件添加，而不是直接输入到 Xcode 中可能更有利，这样我们可以更轻松地使用版本控制来管理它。

在开发过程中，此步骤可能并非每次框架构建都需要，因为它可能会延长构建时间。有几种方法可以分离平台绑定脚本：

- 我们可以在目标的构建步骤中手动启用和禁用它。
- 我们可以构建脚本，使其仅在使用发布设置时执行。
- 与其将脚本添加到主目标的构建阶段中，不如建立一个新的聚合目标，将我们的框架目标作为依赖项连接，并将脚本添加到该目标的构建阶段中。

第一种选择是最简单的。将我们脚本的构建阶段作为最后一个阶段。然后，只需为“通用 iOS 设备”构建我们的目标即可完成；不过，我们需要根据需要停用并重新启用脚本。

第二种选择也相当简单直接。只需将我们的脚本包含在 if 语句中，并确定构建配置是否设置为发布：

```
if [ $CONFIGURATION == Release ]; then
### script-here
fi
```

我更倾向于第三种选择。创建一个名为“Framework”的新聚合目标。然后，将我们的动态框架目标作为依赖项添加，并将脚本添加到新的“Framework”目标中。然后，为“通用 iOS 设备”构建“Framework”目标，当



构建通用二进制文件，且仅在构建仅包含当前所选平台切片的二进制文件时构建框架目标。

## 利用我们的动态框架

我们的动态框架与使用 Apple 操作系统集成的动态链接框架略有不同。因为我们将二进制文件作为 App 的一部分提供，因此必须将其嵌入，以便运行时知道在启动时从 App 内部加载和链接它。

## 开发静态框架

构建静态框架比构建动态框架更复杂，因为 Xcode 不提供合适的模板。因此，我们必须从 Xcode 的静态库模板开始，并添加脚本以将静态库适当地打包为框架。

## 设置我们的项目

创建一个新的 Xcode 项目，这次选择 "Cocoa Touch Static Library" 模板。同样，将此项目命名为 "ExampleKit"，并在其旁边创建一个 git 仓库。

如果我们在到达此点之前构建动态框架，会看到一些差异。ExampleKit.h 似乎不打算作为伞头文件。它为名为 ExampleKit 的类定义了接口，并包含一个用于实现该类的 .m 文件。

首先解决此问题：从 ExampleKit.h 中删除接口定义并删除 ExampleKit.m。

## 开发我们的代码

与之前的示例一样，我们的静态框架将由两个类组成：EKObject 和 EKSession。这里提供了这两个类。将所有四个文件添加到您的项目中，并确保 EKObject.m 和 EKSession.m 包含在您的 ExampleKit 静态库目标中。

## 访问控制

以前，我们可以通过将每个头文件添加到目标并在文件和身份检查器中选择其访问控制级别来应用访问控制。由于此模板并非旨在作为框架，因此不包含此类功能。我们必须手动添加一个头文件阶段。

单击目标设置中 "Build Phases" 部分左上角的加号 (+) 以添加新的 "头文件阶段"。完成此操作后，我们将能够将每个头文件作为成员添加到目标并设置访问控制级别。确保 EKSession.h 和 EKObject.h 为 “public”，但将 ExampleKit.h 从目标成员资格中排除。

## 伞头文件

与动态框架类似，我们将在伞头文件中公开我们的头文件，以一次性导入它们。转到 ExampleKit.h 并按如下方式导入它们：

```
#import <ExampleKit/EKObject.h>
#import <ExampleKit/EKSession.h>
```

构建我们的 “ExampleKit” 目标，并确保其构建没有任何问题。

## 打包

由于我们使用的是面向静态库的模板，因此需要修改目标以生成静态框架。我们的模板不提供所需的目录结构和符号链接，因此需要修改目标的构建设置并编写脚本来完成一些繁重的工作。

## 修改构建设置以支持静态框架

- 将 Public Headers Search Path 选项更改为 include/$(PROJECT_NAME)。
- 将 Dead Code Stripping 设置更改为 NO。
- 将 Strip 的 Style 更改为 Non-Global Symbols。

重新构建我们的静态目标，然后右键单击 “libExampleKit.a” 并选择 “Show in Finder”。我们的静态库已被压缩为一个单一的包和一些头文件。但是，目前没有统一的框架。

## 模块支持

动态框架模板会在构建时自动生成模块映射并将其安装在相应的目录中。Clang Modules 是导入文件的优于 #include（或 #import，即简单的 #include，没有重复）的方法，如果我们希望框架与 Swift 项目兼容，则需要它。创建一个名为 “module.modulemap” 的新空文件。它不需要目标成员资格。

```
framework module ExampleKit {
    umbrella header "ExampleKit.h"

    export *
    module * { export * }
}
```

## 创建包结构

将以下脚本添加为静态库目标的最后一个构建步骤：

```
set -e
export FRAMEWORK_LCON="${BUILT_PRODUCTS_DIR}/${PRODUCT_NAME}.framework"

### Create a Directory for the Actual Headers Location for Version A
mkdir -p "${FRAMEWORK_LCON}/Versions/A/Headers"

### Symbolically Link Headers to their Parse Directory
ln -sfh A "${FRAMEWORK_LCON}/Versions/Current"
ln -sfh Versions/Current/Headers "${FRAMEWORK_LCON}/Headers"
ln -sfh "Versions/Current/${PRODUCT_NAME}" \
    "${FRAMEWORK_LCON}/${PRODUCT_NAME}"

### Copy the Public Headers Into Their Directory
cp -a "${TARGET_BUILD_DIR}/${PUBLIC_HEADERS_FOLDER_PATH}/" \
    "${FRAMEWORK_LCON}/Versions/A/Headers"

### Create the Module Directory
mkdir -p "${FRAMEWORK_LCON}/Modules"

### Copy the Module Map
cp -f "${SRCROOT}/${PRODUCT_NAME}/module.modulemap" \
    "${FRAMEWORK_LCON}/Modules/"
```

现在，为 “Generic iOS Device” 重新生成我们的静态库目标。在 Finder 中显示我们的 libExampleKit.a 产品并检查它！我们现在会注意到，“ExampleKit.framework” 现在除了常规构建产品之外还包含在内。双击应该会揭示一个具有 objective-C 框架正确结构的包。

## 通用支持

与动态框架类似，必须使用脚本为两个平台生成目标，并将它们的二进制文件合并为单个多切片二进制文件。此脚本与动态框架略有不同，但仅略有不同。由于我们本质上是在合并由脚本而非 Xcode 生成的文件，因此需要使用名为 “STATIC LIB” 的环境变量来引用它们。每当您希望制作胖二进制文件时，都会执行此脚本，类似于动态框架。有许多方法可以从我们通常的构建过程中提炼它，以允许我们拥有更多开发自由。

```
set +u

if [[ $SCRIPT_RUNNING ]]
then
    exit 0
fi
set -u
export SCRIPT_RUNNING=1

### Environment Variables
FRAMEWORK_NAME="${PROJECT_NAME}"
STATIC_LIB="${lib${PROJECT_NAME}.a}" # Product of other target
FRAMEWORK_LOCATION="${BUILT_PRODUCTS_DIR}/${FRAMEWORK_NAME}.framework" # Product of script in other target
build phase
OUTPUT_DIR="${PROJECT_DIR}/Release"

### Encapsulate the Xcode Build Process
function build_static_library_and_framework {
    xcrun xcodebuild -project "${PROJECT_FILE_PATH}" \
    -target "${PROJECT_NAME}" \
    -configuration "${CONFIGURATION}" \
    -sdk "${1}" \
    ONLY_ACTIVE_ARCH=NO \
    BUILD_DIR="${BUILD_DIR}" \
    OBJROOT="${OBJROOT}" \
    BUILD_ROOT="${BUILD_ROOT}" \
    SYMROOT="${SYMROOT}" "$ACTION"
}
```

```
### Encapsulate Lipo
function merge_binaries {
    xcrun lipo -create "${1}" "${2}" -output "${3}"
}
```

```
### 1 - Get SDK to determine the platform (iphoneos or
iphonesimulator)
if [[ "$SDK_NAME" =~ ^[A-Za-z]+ ]]; then
SDK_PLATFORM="${BASH_REMATCH[1]}"
else
echo "Could not find platform name from SDK_NAME:
$SDK_NAME"
exit 1
fi
```

```
### 2 - Get the Opposite Platform (iphonesimulator --> iphoneos,
iphoneos --> iphonesimulator)
if [ "$SDK_PLATFORM" == "iphoneos" ]; then
OTHER_PLATFORM=iphonesimulator
else
OTHER_PLATFORM=iphoneos
fi
```

```
### 3 - Get the build directories
CURRENT_DIR=${BUILD_DIR}/${CONFIGURATION}-${SDK_PLATFORM}
OTHER_DIR=${BUILD_DIR}/${CONFIGURATION}-${OTHER_PLATFORM}
```

```
### 4 - Build Opposite Platform
build_static_library_and_framework "${OTHER_PLATFORM}"
```

```
### 5 - Copy the Framework Structure
rm -rf "${OUTPUT_DIR}"
mkdir -p "${OUTPUT_DIR}"
cp -R "${BUILD_DIR}/${CONFIGURATION}-${SDK_PLATFORM}/${PROJECT_NAME}.framework" "${OUTPUT_DIR}/${PROJECT_NAME}.framework"
```

```
### 6 - Merge Into /Release
merge_binaries "${CURRENT_DIR}/${STATIC_LIB}" "${OTHER_DIR}/${STATIC_LIB}" "${OUTPUT_DIR}/${PROJECT_NAME}.framework/${PROJECT_NAME}"
```

在决定如何包含此脚本后，为 “Generic iOS Device” 重新构建目标，我们将在项目文件夹的 /Release 目录中发现我们的静态框架。

## 利用我们的静态框架

在 Xcode 中使用我们的静态库相当于使用 Apple 的任何动态链接平台框架。我们不需要将 ExampleKit.framework 提及为嵌入式二进制文件；只需将其添加到 App 目标的 “Linked Libraries and Frameworks” 目标中，并验证我们的框架包位于应用项目文件夹内。我们可以获得静态 ExampleKit 框架的完成版本和一个正确连接的应用程序。

## 建议

开发通用结构只是战斗的一半。假设我们希望为少数几个有特定用例的个人之外的更多人提供我们的框架使用。在这种情况下，有一些事情我们应该做，以确保它无论在何种情况下都能在完全陌生的代码库中运行。

创建一个不错的框架不能归结为一系列规则；它需要整个视角的转变。我们必须考虑到，我们的用户是一名工程师，可能会尝试用我们的框架完成各种事情。他们可能会访问秘密实现，子类化不应该子类化的东西，并以未预料的方式将我们的自定义数据结构放入集合中。他们可能会编写糟糕的代码，在内存中保留项目太长时间，或错误地应用我们的编程模式。我们的目标是生成尽可能多的潜在情况并提前为它们做准备。

尽管如此，针对各种典型问题，仍有几种解决方案。





## 编译和构建框架

要正确为模拟器和 iPhone 等真实设备构建我们的框架，首先必须拥有适当的架构设置。

打开我们框架的 .xcodeproj 文件，导航到构建设置选项卡，搜索有效架构（Valid Architectures）设置。我们会发现调试和发布选项中已包含 armv7、armv7s 和 arm64 值；如果没有，请添加它们；与真实设备的兼容性需要这些架构。

我们可以在调试和发布模式下为模拟器添加 Any Simulator SDK 选项。将 x86_64 和其他架构添加到此设置中。

## 将应用程序框架上传到 App Store

在为我们的软件创建成功的归档并将其发送到 App Store 之前，请确保以下事项：

- 如果我们想在框架中启用 bitcode，请确保已将 bitcode 设置添加到框架中。进入框架项目设置，为每个目标，在调试和发布模式下将启用 Bitcode（Enable Bitcode）选项更改为 YES。

搜索 bitcode 配置。将 -fembed-bitcode 添加到调试和发布模式，或者将 -fembed-bitcode-marker 添加到调试模式，将 -fembed-bitcode 添加到发布模式。

将位码生成模式（BITCODE GENERATION MODE）添加到用户定义设置（User Defined）部分，然后为调试和发布模式添加 bitcode，或者在调试模式下添加标记，在发布模式下添加 bitcode。

- 打开我们的 App 项目，导航到目标 App 设置，然后进入构建阶段（Build Phases）页面，我们可以在其中添加以下运行脚本（Run Script），以在上传构建之前消除不兼容的架构。

将输入文件路径指定为 our.framework 文件路径，例如

```
$(SRCROOT)/Frameworks/AppColors/AppColors.framework
```

# Objective-C 中的内存管理

内存管理是每种编程语言中必不可少的过程。它是对象在需要时分配内存、在不再需要时释放内存的过程。对象内存管理是一个性能问题；如果应用程序不释放未使用的对象，其内存占用将增加，性能会下降。

Objective-C 内存管理方法可分为两类。

- “手动保留-释放”或 MRR
- “自动引用计数”或 ARC

## “手动保留-释放”或 MRR

在 MRR 中，我们通过独立跟踪项目来显式管理内存。这是通过使用一种称为引用计数的模型来实现的，该模型由 Foundation 类 NSObject 与运行时环境结合提供。

MRR 和 ARC 之间的唯一区别在于，在前者中我们手动处理保留和释放，而在后者中则自动处理。

下图展示了 Objective-C 中内存管理的工作原理示例。

![](img/71198cb7d44aaff73322e67f971b537e_242_0.png)

手动保留-释放。

上图显示了 Class A 对象的内存生命周期。如您所见，保留计数显示在对象下方；当保留计数达到 0 时，该项目被释放，其内存将重新分配给其他对象使用。

NSObject 中的 alloc/init 函数用于构建 Class A 对象。当前保留数为 1。

现在 Class B 保留了 Class A 的对象，Class A 的对象现在具有 2 的保留计数。

然后该项目被 Class C 复制。它现在被构建为 Class A 的新实例，具有相同的实例变量。保留计数为 1，而不是原始对象的保留计数。图中的第二条水平线表示此情况。

Class C 使用 release 方法释放复制的对象，导致保留计数降至 0，项目被销毁。

原始 Class A 对象的保留计数为 2，在销毁前必须释放两次。这是通过使用 Class A 和 Class B 的 release 语句将保留计数分别设置为 1 和 0 来完成的。对象最终被销毁。

## 基本 MRR 规则

- 我们拥有所创建的所有内容：以“alloc”、“new”、“copy”或“mutableCopy”开头的方法用于构建对象。
- 我们可以使用 retain 来获取对象的所有权：接收到的对象通常保证在接收它的方法内保持有效。该方法也可以安全地将对象返回给其调用者。Retain 用于两种场景。
- 我们使用访问器方法或 init 方法来获取我们希望保存为属性值的对象的所有权。
- 为了避免对象因另一个操作而失效。
- 当我们不再需要某物时，必须放弃其所有权：release 消息或 autorelease 消息用于放弃对项目的控制。因此，在 Cocoa 术语中，放弃对项目的所有权被称为“释放”对象。
- 我们不得放弃不拥有的东西的所有权：这是先前提到的政策规范的后果。

```objectivec
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void)sampleMethod;
@end

@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, Everyone \n");
}

- (void)dealloc {
    NSLog(@"Object deallocated");
    [super dealloc];
}

@end

int main() {
    /* my first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass sampleMethod];

    NSLog(@"Retain Count after the initial allocation: %d",
    [sampleClass retainCount]);
    [sampleClass retain];

    NSLog(@"Retain Count after the retain: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"Retain Count after the release: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"SampleClass dealloc will call before this");

    // Should set object to nil
    sampleClass = nil;
    return 0;
}
```

## “自动引用计数”或 ARC

自动引用计数（ARC）采用与 MRR 相同的引用计数方法，但它会在构建时为我们插入适当的内存管理方法调用。对于新项目，我们强烈建议采用 ARC。如果我们使用 ARC，通常不需要知道本章中详细介绍的底层实现，但在某些情况下可能会有所帮助。

在 ARC 中，我们不需要引入 release 和 retain 方法，因为编译器会处理这些。Objective-C 的核心方法论未发生变化。在内部，它使开发人员更容易编写代码，而无需担心保留和释放操作，从而减少编写的代码量和内存泄漏的风险。

Mac OS X 还与 MRR 一起使用一种称为垃圾回收的概念，但自 OS X Mountain Lion 中弃用以来，它就不再被支持。此外，垃圾回收从未可用于 iOS 对象。在使用 ARC 时，OS X 上也不使用垃圾回收。

这是一个 ARC 示例。由于在线编译器不支持 ARC，因此此代码无法运行。

```objectivec
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void)sampleMethod;
@end

@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, everyone \n");
}
- (void)dealloc {
    NSLog(@"Object deallocated");
}
@end

int main() {
    /* my first program in the Objective-C */
    @autoreleasepool {
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass sampleMethod];
    sampleClass = nil;
    }
    return 0;
}
```

## 防止内存相关问题的有效程序

不当内存管理会导致两种主要类型的问题：

- 释放或擦除当前正在使用的数据。
- 这通常会导致程序崩溃，或者在最坏的情况下，用户数据损坏。
- 内存泄漏是由于未能释放非活动数据引起的。
- 当分配的内存未被释放，尽管永远不会再次使用时，就会发生内存泄漏。由于内存泄漏，我们的程序使用的内存量不断增加，这可能导致系统性能不佳或我们的应用程序终止。

## 使用分析工具调试内存问题

我们可以使用 Xcode 中包含的 Clang 静态分析器在编译时查找代码中的缺陷。

如果确实出现内存管理问题，我们可以使用其他工具和方法来识别和诊断问题。

技术笔记 TN2239《iOS 调试魔法》中解释了许多工具和方法，包括使用 NSZombie 来帮助检测过度释放的对象。

可以使用 Instruments 来监控引用计数事件并检测内存泄漏。

## 内存管理的目标

任何内存管理系统的目标都是降低程序的内存占用。通过控制应用程序中生成的对象的生命周期来实现这一点。根据内存管理最佳实践，对象只应在必要的时间内存在，而不能多存在一毫秒。

iOS 和 OS X 应用程序已开发出一种对象所有权模型。内部引用计数机制跟踪有多少个所有者



## 避免崩溃

每个对象都有引用计数。当一个项目被声明为自己的时，引用计数加一。反之亦然。在项目被释放（即不再需要时），其引用计数会减少。只要引用计数大于零，对象的存在就得到保证。然而，一旦计数趋近于零，操作系统就被允许删除它。

历史上，开发者使用NSObject协议提供的特定内存管理方法手动管理对象的引用计数。这种方式称为手动保留释放（Manual Retain Release，MRR）。自动引用计数（Automatic Reference Counting，ARC）在Xcode 4.2中实现，用于自动插入这些方法调用。

手动调节对象所有权可能既困难又耗时，主要原因是程序员在使用对象时必须记住放弃对对象的占有。这是一个必需但并非总是可行的例行程序。这意味着每个alloc、retain和copy调用都必须与同一对象上的release或autorelease配对。

如果这些调用不平衡，将会发生内存泄漏或悬空指针。如果对象未被释放，其底层内存将永远不会被移除，从而导致内存泄漏。少量泄漏对您的软件没有可察觉的影响。然而，如果使用了足够多的内存，软件最终将崩溃！相比之下，如果我们反复尝试释放一个对象，就会出现所谓的悬空指针。当我们尝试访问悬空指针时，您将请求一个无效的内存位置，软件很可能再次失败。

## 强引用与弱引用

强引用和弱引用都存在于对象之间。强引用意味着所有权；强属性会增加对象的引用计数。被引用对象是引用项的所有者。弱引用意味着被引用的对象不拥有该引用项。弱引用不会增加对象的引用计数。一个项目的生命周期由指向它的强引用数量定义。只要一个项目被强引用，它就不会被释放。弱引用标识不维持被引用对象生命周期的引用。如果对象没有强引用，则弱引用为null。在ARC中，Strong是对象类型的默认属性。只要有强指针指向，一个项目就被视为“存活”。

## 原子与非原子

原子性涉及类或对象在多线程环境中的行为。原子访问器保证在访问变量的线程中，值被完全设置或检索。

在设置或检索特定属性时，原子访问器被认为是线程安全的。

原子访问器不保证整个类的线程安全。它们仅确保在设置期间不访问该属性。

将访问器设为原子会降低速度，因为编译器在访问我们的值时必须运行更多指令。

当可能存在线程时，将它们设为原子。

如果知道它们不在线程环境中被访问，则将它们设为非原子。因此，nonatomic比atomic快得多。

nonatomic用于指示被引用对象不是线程安全的。这意味着该项无法同时处理多个请求。它定义了一个不维持对象存在的引用。如果对象没有强引用，则弱引用为null。

# iOS中的设计模式

iOS设计模式有助于为构建App时遇到的常见难题（例如创建复杂的代码结构和管理代码）提供可重用的解决方案。简而言之，它是一种用于重用和理解代码的模板。

有多种设计模式可用于创建流畅的iOS应用程序。我们可能知道如何构建一个iOS App，但要成功且高效地设计iOS App，必须首先掌握iOS设计模式。虽然设计模式可能不花哨，大多数开发者可能不会太关注它们，但它们非常重要。设计模式是典型软件开发挑战的可重用解决方案。

设计模式只是一个模板，帮助开发者编写易于理解且可重用的代码。此外，使用设计模式使开发者能够相对简单且快速地修改或替换代码片段。

由于Cocoa的构建方式，Cocoa开发者会发现他们已经在使用iOS模式。这些设计模式旨在帮助开发者遵循最佳实践，以加速和简化开发过程。

设计模式是常见软件设计挑战的可重用解决方案。它们是旨在帮助我们编写易于理解和重用的代码的模板。以下是最常见的Cocoa设计模式：

- 创建型：Singleton
- 结构型：Decorator、Adapter和Facade
- 行为型：Observer和Memento

## 外观模式

外观模式为复杂子系统创建统一的用户界面。它不向用户提供一组类和API，而是仅提供一个基本的统一API。

![](img/71198cb7d44aaff73322e67f971b537e_249_0.png)

外观设计模式。

这种设计有助于处理许多类，尤其是当这些类难以使用或理解时。如果外观下的类预计会发生变化，外观类可以保持相同的API，而幕后事物在变化。例如，如果您决定更新后端服务，我们只需更改使用我们API的代码，而不需要更改Facade中的代码。

### 何时使用外观模式？

- 在开发复杂子系统期间，设计模式提供简单且一致的接口。
- 外观设计模式用于将子系统拆分为多个层级。

### 外观设计模式示例

计算机启动是外观设计模式的最佳示例。计算机启动需要许多组件，例如RAM、硬盘和主板。计算机将通过单一界面呈现所有功能，以简化过程。

外观设计模式通过隐藏系统的复杂性并便于客户端访问系统，实现相同的目标。

## 装饰器模式

装饰器设计在不修改代码的情况下，动态地向对象添加行为和责任。它是子类化的替代方案，通过将类包装在另一个对象中来改变类的功能。

类别（Category）和委托（Delegation）是Objective-C中这种模式的两个典型实现。扩展（Extensions）和代理（Delegate）是Swift中这种范式的两个非常典型的实现。

这用于将特定于实现的行为与通用类分离。许多iOS UI组件，例如UIScrollView，使用委托来控制其行为。由于这是应用程序特定的工作，UIScrollView类不知道滚动的内容。为了向应用程序通知滚动事件，使用UIScrollViewDelegate。应用程序可以实现委托并拦截UIScrollView提供的滚动事件。

### 何时使用装饰器模式？

当需要扩展时，使用装饰器设计模式。例如，Windows操作系统功能需要“可选”组件，如标题栏、状态栏和滚动条。

对象也实现这种设计风格的“装饰”扩展。这些对象具有相似的接口、特性、超类和中间超类。

### 装饰器风格设计示例

装饰器动态地为对象分配额外责任。装饰在松树或冷杉树上的装饰物被称为装饰器。用灯饰、花环、糖果杖、玻璃装饰品等装饰一棵树。

这些装饰对树的整体美感影响不大，无论是否存在，它仍然被识别为圣诞树。安装可以“点亮”圣诞树的灯饰，可能会显示额外功能。





## MEMENTO

备忘录模式将我们的信息保存在某个地方。这种外部化的状态稍后会被恢复，而不会破坏封装；私有数据保持私有。归档、序列化和状态恢复是备忘录模式实现的示例。

## ADAPTER

适配器设计模式将一个类的接口转换为客户所期望的另一个接口。适配器使得接口不兼容的类能够协同工作。它将客户端与目标对象的类解耦。苹果使用协议来完成其任务。你可能熟悉 UITableViewDelegate、UIScrollViewDelegate、NSCoding 和 NSCopying 等协议。以 NSCopying 协议为例，任何类都可以实现标准的复制功能。

### 何时使用适配器？

- 当需要第三方类，但其接口与实际应用程序的代码不匹配时。
- 在缺乏专用功能且可扩展性有限时，适配器用于现有子类。

### 适配器模式示例

假设你有一个 Bird 类，包含 fly() 和 发出声音 方法。此外，ToyDuck 类有一个 squeak() 函数。现在你缺少 ToyDuck 对象，想用 Bird 对象来替换它们。鸟类具有可比拟的技能，但它们的接口不同；因此，我们不能直接使用它们。因此，我们将使用适配器模式。鸟将是我们的客户端，而 ToyDuck 将是我们的客户。

## OBSERVER

观察者设计模式在对象之间建立一对多的依赖关系，这样当一个对象的状态改变时，它的所有依赖者都会立即收到通知并相应更新。观察者模式本质上是一种发布-订阅范式，主题与其观察者之间松耦合。观察者与被观察对象之间可能存在通信，而双方无需过多了解对方。观察者模式在 Cocoa 中有两种实现方式：通知（Notifications）和键值观察（Key-Value Observing, KVO）。委托（Delegate）：用于防止将特定于实现的行为包含在通用类中。许多 iOS UI 组件，例如 UIScrollView，使用委托来控制其行为。由于这是应用程序特定的工作，UIScrollView 类不知道滚动的内容。为了向应用程序通知滚动事件，使用 UIScrollViewDelegate。应用程序可以实现委托并拦截 UIScrollView 提供的滚动事件。

### 何时应该使用观察者模式？

当需要扩展时，使用装饰器设计模式。例如，Windows 操作系统功能需要“可选”组件，如标题栏、状态栏和滚动条。对象也实现这种设计风格的“装饰”扩展。这些对象具有相似的接口、特征、超类和中间超类。

### 观察者风格设计示例

装饰器动态地为对象分配额外职责。挂在松树或冷杉树上的装饰物被称为装饰器。用灯饰、花环、糖果杖、玻璃装饰品等装饰一棵树。这些装饰物对树的整体美观影响不大，无论是否存在，它都仍然被视为圣诞树。安装灯饰可以“点亮”圣诞树，可能会显示额外功能。

## STRATEGY

策略模式允许在运行时修改算法的行为。我们可以使用接口构建一组算法，并将其封装并使其可互换，从而使我们能够在运行时选择要执行的算法。

## FACTORY

工厂方法设计使从代码库中添加或删除新类型变得更加容易。我们只需要一个新类和一个新工厂来创建新类型。

## COMMAND

命令设计模式将请求封装为对象，允许你使用不同的请求对客户端进行参数化、排队或记录请求，并支持可撤销的操作。请求对象将一个或多个操作连接到单个接收器。命令模式区分了发出请求的对象和接收并执行请求的对象。例如，目标动作机制。

## COMPOSITE

组合设计模式将关联元素组装成树结构，以描述部分-整体层次结构。它允许客户端以一致的方式处理单个对象和对象组合。它是模型-视图-控制器聚合模式的一个组成部分。例如，视图层次结构。

## ITERATOR

迭代器设计模式允许顺序访问集合或其他聚合对象的组件，而无需披露其底层表示。迭代器模式将集合项目的访问和遍历从集合本身移动到迭代器对象。迭代器提供访问集合项目的接口，并维护当前元素的位置。不同的迭代器可能实现不同的遍历策略。例如，枚举器。

## MEDIATOR

中介者设计模式指定一个封装一组对象如何通信的对象。中介者通过防止对象显式地相互引用来鼓励松耦合，使我们能够独立地修改它们的交互。这提高了某些对象的可重用性。在这种范式中，“中介者对象”集中了系统组件之间复杂的通信和控制逻辑。这些对象在其状态改变时通知中介者对象，并响应中介者对象提出的请求。示例包括 AppKit 框架中的控制器类和 UIKit 中的视图控制器。

## SINGLETON

单例设计模式确保一个类只有一个实例，并提供访问该实例的全局访问点。该类跟踪其唯一实例并防止生成更多实例。

当单个对象提供对全局资源的访问是合理的时，应使用单例类。通常，它采用延迟加载，仅在首次需要时生成实例。

### 何时应该使用单例设计模式？

如果我们需要管理资源，应该实现这种设计技术。我们必须用更高效、更节省资源的连接池 HTTP 客户端来替换单例。

### 单例模式示例

当只需要一个类的一个实例或单个对象副本时，指示使用单例功能。允许对单个实例进行全局访问。它采用延迟加载策略，在首次尝试时创建单个实例。

## MVC

- 模型：负责领域数据或操作数据的数据访问层；例如，考虑“Person”或“PersonDataProvider”类。
- 视图：负责 iOS 环境中的表现层（GUI）；考虑所有以“UI”前缀开头的内容。
- 控制器/展示器/视图模型：模型和视图之间的粘合剂或中介者，通常负责通过响应视图上的用户操作来调整模型，并使用模型更改更新视图。

![](img/71198cb7d44aaff73322e67f971b537e_254_0.png)

MVC 模型。

视图控制器拥有模型并包含视图。问题是，我们过去习惯在视图控制器中同时编写控制器和视图代码。这使视图控制器变得复杂。这就是为什么它被称为庞大的视图控制器。在开发视图控制器测试时，必须模拟视图及其生命周期。然而，视图很难模拟。而且，如果我们只是测试控制器逻辑，不想伪造视图。所有这些因素都导致编写测试变得困难。

![](img/71198cb7d44aaff73322e67f971b537e_255_0.png)

MVC 的视图控制器。

## MVP

![](img/71198cb7d44aaff73322e67f971b537e_255_1.png)

MVP 模型。

模型-视图-展示器包含三个元素：展示器（与 UIKit 无关的中介者）、被动视图（UIView 和/或 UIViewController）和模型。该模式将视图标识为 UI 事件的接收器，调用所需的展示器。实际上，展示器负责使用模型提供的新数据更新视图。视图与模型的连接较松散。负责将模型链接到视图的是展示器。基于接口



与视图的交互有助于单元测试。通常，View 到 Presenter 是一对一映射。复杂视图可能有多个演示者。

## MVVM

在 MVVM 中，View 仅包含布局、动画和初始化 UI 组件等视觉方面。ViewModel 是存在于 View 和 Model 之间的特定层。ViewModel 是 View 的权威表示。换句话说，ViewModel 提供一组接口，每个接口代表 View 中的 UI 组件。我们使用"绑定"方法将 UI 组件链接到 ViewModel 接口。

具体来说，在 iOS 编程中的 MVVM 中，View 由 UIView/UIViewController 表示。我们只执行：

- 启动、布局和显示 UI 组件。
- 将 UI 元素连接到 ViewModel。

相比之下，我们在 ViewModel 中执行以下操作：

- 创建控制器逻辑，包括分页和错误处理。
- 编写表现逻辑并提供 View 接口。

## 功能评估

MVVM View 比 MVP View 拥有更多职责，尽管在我们的小示例中这并不立即明显。因为前者通过建立绑定从 View Model 改变其状态，而后者将所有事件传输到 Presenter 而不自我更新。

可测试性 – View Model 不知道 View，仅允许我们对其进行测试。View 会被检查，但由于它依赖于 UIKit，我们可能希望避免对其进行测试。

易于使用 – 在我们的示例中，它与 MVP 拥有相同数量的代码，但在实际 App 中，如果我们需要将 View 的所有事件发送到 Presenter 并手动更新 View，那么使用绑定时 MVVM 会更加精简。

## VIPER

### MVVM 的困难：

在 iOS 上，由于缺乏绑定以及倾向于继续将太多任务从视图控制器类转移到视图模型类，这一问题更加复杂。

如果没有良好、可重用、经过测试且单一职责的组件，任何 MVVM 解决方案的使用都受到限制。

仅仅声明"我们正在使用 MVVM"或在项目中拥有 MVVM 的基本实现而不分析它如何改善我们的代码重用、效率和对单一职责原则的遵守，都可能误导我们对设计有多有益或可维护的认识。

VIPER 将 Clean Architecture 应用于 iOS 应用程序。Objective-C 中的 VIPER 是 View、Interactor、Presenter、Entity 和 Routing 的缩写。Clean Architecture 将应用程序的逻辑框架分为不同级别的责任。这使得分离依赖项（例如我们的数据库）并在层边界处测试交互变得容易。

### 主要的 VIPER 组件如下：

- View：它显示 Presenter 指示的内容，并将用户输入传达给 Presenter。
- Interactor：它包含由用例提供的业务逻辑。
- Presenter：它包含用于准备显示材料（由 Interactor 提供）以及响应用户输入（通过从 Interactor 请求新数据）的视图逻辑。
- Entity：它存储 Interactor 使用的基本模型项。
- Routing：它包含导航逻辑，详细说明显示屏幕的顺序。

## 使用 iOS 设计模式有哪些优势？

设计模式改进了接口的定义，并且是特定于设备的。但是，使用代码并将其添加到特定模板完全取决于我们。下表总结了使用 iOS 设计模式的优势。

| 优势 | 说明 |
| :--- | :--- |
| 提供经过测试的解决方案 | 设计模式帮助您解决软件开发挑战，并指导我们完成所有阶段。 |
| 代码统一 | 设计模式还通过提供针对特定故障和限制进行测试的标准解决方案来帮助我们解决问题。在组织和开发时，它将帮助我们识别 App 架构设计中的错误。 |
| 共同词汇 | 其他开发人员可以通过仅表达给定设计模式的名称，轻松理解您为解决难题所创建的解决方案。 |

## 准备使用 iOS 设计模式开发 iOS 应用程序

本教程提供了在 iOS 应用程序中简单使用的顶级 iOS 设计模式。我们了解了使用 iOS 设计模式的定义、示例和理由。

使用上述 iOS 设计模式可能会显著增强我们的 App 开发。

如果我们想要设计 iOS 移动应用程序，请咨询我们经验丰富的 App 开发团队。作为领先的 iOS 移动 App 开发公司，我们可以利用最新的 iOS 设计原则，协助创建功能完整的 iOS 应用程序。

在本章中，我们介绍了代码管理及其相关示例。

## BIBLIOGRAPHY

1. Objective-C 内存管理。
2. 高级内存管理编程指南。
3. iOS：设计模式：Chetan Aggarwal。
4. 开发强大 iPhone 应用的九大最佳 iOS 设计模式。
5. Objective-C 内存管理 – https://www.tutorialspoint.com/objective_c/objective_c_memory_management.htm，访问日期：2022 年 5 月 13 日。
6. 内存管理 – https://livebook.manning.com/book/objective-c-fundamentals/chapter-9/，访问日期：2022 年 5 月 13 日。
7. Objective-C 编程：创建您的第一个程序 – https://www.informit.com/articles/article.aspx?p=2159356，访问日期：2022 年 5 月 13 日。
8. 创建您的第一个 Objective-C 应用程序 – https://andybargh.com/create-your-first-objective-c-application/，访问日期：2022 年 5 月 13 日。
9. 为 iOS 应用创建自定义 Objective-C 框架 – https://prathma.medium.com/creating-your-custom-objective-c-framework-for-ios-apps-5d5cf995c6c7，访问日期：2022 年 5 月 13 日。
10. 关于内存管理 – https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html，访问日期：2022 年 5 月 13 日。
11. Objective-C 中的内存管理 – https://medium.com/@jalCodes/memory-management-in-objective-c-7acc362d0caf，访问日期：2022 年 5 月 13 日。
12. 开发强大 iPhone 应用的最佳 iOS 设计模式 – https://www.spacetechnologies.com/blog/ios-design-patterns，访问日期：2022 年 5 月 13 日。

# 代码优化

## 本章内容

- 优化技巧
- 编写安全代码
- 最佳编码实践
- 安全性和加固思路

上一章介绍了 Objective-C 中的框架、内存管理和系统设计。在本章中，我们将讨论代码优化。

## 编译时的 Objective-C 代码优化

代码优化是指开发或重写代码，使程序使用最少的内存或磁盘空间，需要最少的 CPU 时间或网络带宽，或最有效地利用额外的内核。

代码编译是必要的程序之一（连同链接、捆绑资源、代码签名等）。

我们的源代码最初是用高级编程语言（如 Objective-C、Swift 或 C++）创建的。编译器的责任是将我们的高级源代码转换为低级机器代码以生成可执行程序。存在其他类型的编译器，但在 iOS/macOS 生态系统中，我们只处理前端编译器和后端编译器。前端将我们的源代码转换为后端可以理解的中间语言。后端将此中间表示转换为机器代码，同时考虑单独的操作系统和处理器架构。这是这两个实体的核心。

Swift 和 Objective-C 存在不同的管道，尽管 LLVM 支持两者。

LLVM 是一个大型项目，由作为后端的 LLVM Core、作为 C 语言家族（C/Objective-C/C++/Objective-C++）的"LLVM 原生"前端的 Clang，以及前端和后端之间的交互协议组成。该协议的主要组件是 LLVM IR（中间表示）——前端和后端都可以理解的中间语言。LLVM Core 无关紧要是哪个前端生成了源代码的 IR 代码。Core 只需操作此表示来构建可执行文件或动态库。

## Objective-C 管道

因此，经典 Objective-C 代码的管道如下所示：

![](img/71198cb7d44aaff73322e67f971b537e_260_0.png)

Objective-C 管道。

如您所见，Clang 对我们的代码进行的第一个转换是开发 AST"（抽象语法树）——一种表示，其中所有函数、运算符、变量、声明等都是巨大语义树的节点。以下是 AST 示例：

```
$ cat test1.cc
int f(int y) {
int result = (y / 42);
return result;
}
```

然后它变为：

```
$ clang -Xclang -ast-dump -fsyntax-only test1.cc
TranslationUnitDecl 0x5ea0d0 <<<invalid
sloc>>> >>>
```





```
'-FunctionDecl 0x5aeb50 <test.cc:1:1,
line:4:1>: f ' (int) '
|-ParmVarDecl 0x5aeea90 <line:1:7, col:11> x
'int'
|-CompoundStmt 0x5aead88 <col:14, line:4:1>
|-DeclStmt 0x5aead10 <line:2:3, col:24>
|-VarDecl 0x5aaea10 <col:3, col:23> result
'int'
|-ParenExpr 0x5aaeaf0 <col:16, col:23>
'int'
|-BinaryOperator 0x5aaeac8 <col:17, col:21> 'int' '/'
|-ImplicitCastExpr 0x5aaeab0 <col:17>
'int' <lvalueToRValue>
|-DeclRefExpr 0x5aaea68 <col:17> 'int' 'int'
lvalue ParmVarRef 0x5aaea90 'x' 'int'
-IntegerLiteral 0x5aaea90 <col:21>
'int' 42
-ReturnStmt 0x5aead68 <line:3:3, col:10>
-ImplicitCastExpr 0x5aead50 <col:10> 'int'
<lvalueToRValue>
-DeclRefExpr 0x5aead28 <col:10> 'int'
lvalue Ref 0x5aeeac10 'result' 'int'
```

AST 随后被翻译为 LLVM IR，这是一种较低级别（人类可读性较低）的表示，但源代码的某些部分可能仍可理解（有关该语言的全面描述可在此处找到）：

```
int main()
{
return 0;
}
```

随后转换为

```
define i32 @main() #0 {
 %1 = alloca i32, align 4
 store i32 0, i32* %1
 ret i32 0
}
```

Clang 将 LLVM IR 传递给 LLVM Core，在适当时进行优化，并将代码转换为目标特定的机器代码。因此，我们得到一系列目标文件 (*.o)，随后将它们链接并组合成可执行文件或动态库。此最终输出通常称为“a.out”、“dylib”或“.so”文件。

如前所述，LLVM Core 是代码优化发生的地方，而中间表示是这些优化的源泉。

以下是 LLVM 优化级别及其简要描述：

- None [-O0]: 编译器不优化源代码。使用此选项时，编译器旨在降低编译成本，并提供调试所需的预期结果。语句是独立的：如果在语句之间使用断点暂停程序，您可以向任何变量添加新值，或将程序计数器移动到函数中的任何其他语句，并从源代码获得预期结果。在开发期间使用此选项，当我们打算解决逻辑问题并需要快速编译时间时。不要为我们的可执行文件使用此发布选项。

- Fast [-O1]: 编译器执行简单优化以提高代码性能，同时减少对编译时间的影响。此外，此选项在编译期间消耗更多 RAM。

- Faster [-O2]: 编译器执行几乎所有可用优化，这些优化不需要在空间和时间之间进行权衡。此选项阻止编译器进行循环展开和函数内联。此选项改善了编译时间和生成代码的性能。

- Fastest [-O3]: 编译器执行所有优化以提高生成代码的性能。此选项可能导致生成的代码更大，因为编译器会积极内联例程。（通常不建议选择此选项。）

- Fastest, Smallest [-Os]: 编译器执行通常不会增加源代码大小的所有优化。这是发布代码的首选方法，因为它减少了可执行文件的内存占用。

- Quickest and Aggressive Optimisation [-Ofast]: 此选项允许“最快”以及可能违反严格标准合规性但对编写良好的代码应能正常工作的激进优化。

## 安全代码

- **不正确的平台使用：** 要保存敏感数据，请使用足够的钥匙串安全性。

- 钥匙串安全：确保程序在用户登出时删除用户的数据。

与程序关联的钥匙串数据在卸载后不会默认清除。如果用户重新安装软件并尝试使用不同用户登录，可能会无意中访问之前用户的帐户。为避免这种情况，请确保在重新安装后首次启动时检查并删除相关应用程序的钥匙串数据。以下代码可用于执行擦除过程：

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    //Clear keychain on the first run in case of reinstallation
    if ([[NSUserDefaults standardUserDefaults] objectForKey:@"FirstRun"]) {
    // Delete the values from the keychain
    here
    [[NSUserDefaults standardUserDefaults] setValue:@"" forKey:@"FirstRun"];
    [[NSUserDefaults standardUserDefaults] synchronize];
    }
}
```

根据 kSecAttrAccessible 属性，iOS 提供以下受限保护类：

- kSecAttrAccessibleAlwaysThisDeviceOnly: 钥匙串数据始终可访问，无论设备是否锁定。这些数据不会包含在 iCloud 或本地备份中。

- kSecAttrAccessibleAfterFirstUnlock: 重启后，在用户首次解锁设备之前，无法访问钥匙串数据。

- kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly: 重启后，在用户首次解锁设备之前，无法访问钥匙串数据。此属性的项目不会转移到新设备。因此，在从不同设备的备份恢复时，这些项目将丢失。

- kSecAttrAccessibleWhenUnlocked: 仅在用户解锁设备时才能访问钥匙串数据。

- kSecAttrAccessibleWhenUnlockedThisDeviceOnly: 仅在用户解锁设备时才能访问钥匙串中的数据。这些数据不会包含在 iCloud 或本地备份中。

- kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly: 仅在设备解锁时才能访问钥匙串数据。仅当设备上设置了密码时，此保护类才可用。这些数据不会包含在 iCloud 或本地备份中。

- 不安全的数据存储：不建议在客户端存储敏感数据。

如果应用程序使用 OAuth 进行登录，则仅可在钥匙串本地保留刷新令牌。

在使用离线身份验证登录时，请使用基于密码的密钥派生函数 2。

## 通过 HTTPS 响应缓存的安全漏洞

登出后，最好删除任何缓存的响应。

```
[[NSURLCache sharedURLCache] removeAllCachedResponses];
```

实现 URLSession 的 Ephemeral 配置属性，而非 cookie，以便在 RAM 而非本地缓存中存储与会话相关的数据。

还可以通过将缓存策略设置为 .notAllowed 来禁用缓存。这将防止在内存或磁盘中存储缓存。

## 后台恢复时的屏幕截图数据泄露

```
@property (UIImageView *)backgroundImage;
- (void)applicationDidEnterBackground:(UIApplication *)application {
    UIImageView *myBanner = [[UIImageView alloc]
    initWithImage:@"overlayImage1.jpg"];
    self.backgroundImage = myBanner;
    [self.window addSubview:myBanner];
}
```

- 不安全的通信：不建议使用 HTTP、FTP 等不安全协议。

应避免通过其他渠道（例如 SMS、MMS 或通知）发送敏感数据。

所有通信都应通过支持以下内容的安全通道进行：

- 不支持协议的 SSL 版本。

- 不支持位数小于 128 位的加密算法。

- 禁用 NULL、MD5、SHA1、MD4、RC4 和 CBC 加密套件。

- SSL 证书必须有效，并由 CA 颁发。

- 在 iOS 9 及更高版本中，应用传输安全（ATS）默认启用。

- 正确实现 ATS 例外。

- 确保在任何 NSURL 调用中都不允许使用自签名或错误的证书。

- 建议仅支持 TLSv1.2 和 TLSv1.3。

- 为防止中间人攻击，请使用 SSL 证书固定。

## SSL 证书固定

这可以通过从头开始开发或使用下列框架之一来实现：

- AFNetworking 提供全面的网络库解决方案。

- TrustKit 是一个开源框架，可简化在 Objective-C 和 Swift 中实现 SSL 证书固定。





Apple 的 NSURLSession API 用于安全通信。

```objc
(void)URLSession: (NSURLSession *)session didReceiveChallenge: (NSURLAuthenticationChallenge *)challenge completionHandler:(void (^)(NSURLSessionAuthChallengeDisposition, NSURLCredential *_Nullable))completionHandler {
    // Get the remote certificate
    SecTrustRef serverTrust = challenge.protectionSpace.serverTrust;
    SecCertificateRef certificate = SecTrustGetCertificateAtIndex(serverTrust, 0);
    // Set the SSL policies for domain name check
    NSMutableArray *policies = [NSMutableArray array];
    [policies addObject:(__bridge transfer id) SecPolicyCreateSSL(true, (__bridge CFStringRef) challenge.protectionSpace.host)];
    SecTrustSetPolicies(serverTrust, (__bridge CFArrayRef)policies);
    // Evaluate the server certificate
    SecTrustResultType result;
    SecTrustEvaluate(serverTrust, &result);
    BOOL certificateIsValid = (result == kSecTrustResultUnspecified || result == kSecTrustResultProceed);
    // Get the local and remote cert data
    NSData *remoteCertificateData = CFBridgingRelease(SecCertificateCopyData(certificate));
    NSString *pathToCert = [[NSBundle mainBundle] pathForResource:@"github.com" ofType:@"cer"];
    NSData *localCertificate = [NSData dataWithContentsOfFile:pathToCert];
    // pinning check
    if ([remoteCertificateData isEqualToData:localCertificate] && certificateIsValid) {
        NSURLCredential *credential = [NSURLCredential credentialForTrust:serverTrust];
        completionHandler(NSURLSessionAuthChallengeUseCredential, credential);
    } else {
        completionHandler(NSURLSessionAuthChallengeCancelAuthenticationChallenge, NULL);
    }
}
```

- 不安全的身份验证：根据应用程序的业务要求实现以下会话：
  - 我们建议在高度敏感的应用程序中，如果用户会话处于非活动状态超过 5 分钟，则终止该会话。
  - 如果程序从后台状态返回，用户必须重新进行身份验证。
  - 如果用户点击注销按钮，应正确终止客户端和服务器端的用户会话。

由于临时会话不使用持久存储，因此它们是最佳实践。

- 加密不足：对称加密的首选技术是 AES，密钥至少为 128 位并使用安全模式。
  非对称加密应使用 2048 位的 RSA 或安全曲线的 ECC。

请改用 arc4random() 作为随机数生成器，因为它在 Objective-C 中是一种不安全的方法。

为安全随机数生成，请使用 SecRandomCopyBytes。

避免使用下面描述的加密方法，因为它们不安全。

- DES, 3DES
- RC2
- RC4
- BLOWFISH
- MD4
- MD5
- SHA1

下面列出的算法是推荐的：

机密性算法：AES-GCM-256 或 ChaCha20-Poly1305。

SHA-256、SHA-384、SHA-512、Blake2 和 SHA-3 家族是完整性算法的示例。

数字签名算法：RSA（3072 位及更高）、带 NIST P-384 的 ECDSA。

RSA（3072 位及更高）、DH（3072 位及更高）、带 NIST P-384 的 ECDH。

- 授权不安全：应用程序应避免使用可猜测数字的 id 引用。

服务器端应执行授权检查。

对所有服务器端请求强制执行授权检查。

- 客户端代码可靠性

- 缓冲区溢出

- 避免使用 sprintf()、gets() 和 getpw() 等不安全的函数

- 建议对 str 缓冲区强制执行限制大小 gets(str, sizeof(str))；

- 为避免溢出或下溢攻击，请在应用程序中提供以下安全标志。

- 开发 App 时，启用地址空间布局随机化 (ASLR)。它在 iOS 4.3 和 macOS 10.7 中默认启用。在此版本之前，我们需要通过包含 -pie 参数来显式激活它。

- 应用程序应构建为设置非可执行 (NX) 标志（允许栈执行）。这使操作系统能够将特定内存区域标识为非可执行。

- 为降低损坏的可能性，请启用栈金丝雀。

- -fstack-protector 选项仅允许为缓冲区大于 8 字节（例如栈上的字符串）的函数启用栈金丝雀，并且在构建 macOS 10.6 及更高版本时默认启用。

- -fstack-protector-all 开关允许为所有函数启用栈金丝雀。

- D_FORTIFY_SOURCE：它为许多原本没有边界检查的例程添加了静态和动态边界检查（sprintf、vsprintf、snprintf、vsnprintf、memcpy、memcmp、memmove、memset、strcpy、stpcpy、strncpy、strcat 和 strncat）。如果级别设置为 1（-D_FORTIFY_SOURCE=1），则仅执行编译时检查。在构建 macOS 10.6 及更高版本时，默认启用级别 1。级别 2 包含额外的运行时验证。

- MallocCorruptionAbort：一个环境变量，指示 32 位 App 在堆结构损坏时中止 malloc 调用。64 位 App 中默认启用堆损坏时中止。

- 不应过度嵌套“if”、“for”、“while”、“switch”和“try”等控制流表达式。

- 发生异常时，实现适当的错误处理机制：

```cpp
void save() {
    try {
        saveDocument();
    } catch (const std::exception& ex) {
        log << "Exception while saving document: "
        << ex.what();
    }
}
```

- 代码篡改：移动安全测试指南描述了可能使调试应用程序变得困难的以下因素：
  - ptrace：这是 App 用于观察和操纵其他进程的最常用系统调用。

- 功能过多：删除任何不打算发布到生产环境的秘密后门功能或其他内部开发安全控制。

检查生产环境中是否已打开所有安全防护。

在生产环境中，不要在日志文件中保存任何敏感数据。

## 使用 Objective-C 编码规范的最佳实践

这些标准中的大部分旨在与 Apple 的文档和社区认可的最佳实践保持一致。有些受个人偏好影响。本节试图提供一种标准的做法，以便每个人都遵循相同的程序。建议做一些我们不特别喜欢的事情，以便与其他人保持一致。

本节主要面向 iOS 开发，但也适用于 Mac。

### 运算符

```objc
NSString *foo = @"bar";
NSInteger answer = 52;
answer += 8;
answer++;
answer = 50 + 2;
```

为与其他运算符保持一致，++、-- 等应放在变量之后而非之前。除非只有一个操作数，否则运算符应始终用空格分隔。

### 类型

根据 Apple 的最佳实践和 64 位安全性，应使用 NSInteger 和 NSUInteger 而不是 int、long 等。出于相同原因，建议使用 CGFloat 而不是 float。此代码为 64 位系统做好了未来兼容。

应优先使用 Apple 类型而不是基本类型。例如，处理时间间隔时，应使用 NSTimeInterval 而不是 double，即使它们是等价的。这被视为推荐做法，并能产生更易读的代码。

### 方法

```objc
- (void)someMethod {
    // Do the stuff
}
```

在 – 或 + 与返回类型（此处为 void）之间始终留出一个空格。返回类型和方法名之间绝不应有空格。
冒号前后绝不应有空格。如果参数类型是指针，类和 * 之间应始终有一个空格。
方法结束与开括号之间应始终有一个空格。初始括号绝不应出现在下一行。
方法之间应始终有两个换行。这对应于多个 Xcode 模板（尽管略有不同），并提高了可读性。

### Pragma Mark 和实现组织

UIView 示例：

```objc
#pragma mark - NSObject
- (void)dealloc {
    // Release...
    [super dealloc];
}

#pragma mark - UIView
- (id)layoutSubviews {
    // Stuff...
}

- (void)drawRect:(CGRect)rect {
    // Drawing-code
}
```

方法应按继承关系分组。如果前面的示例中使用了一些 UIResponder 方法，则应将它们放在 NSObject 和 UIView 方法之间，因为它们位于继承链的该位置。

### 控制结构

控制结构后应始终有一个空格（例如 if、else 等）。





### If/Else

```
if (button.enabled) {
    // Stuff...
} else if (otherButton.enabled) {
    // Other stuff...
} else {
    // More stuff...
}
```

else 语句应与前面的 if 语句位于同一行。

```
// Comment explaining conditional
if (something) {
} // Do-stuff

// Comment explaining alternative
else {
    // Do the other stuff
}
```

如果我们想在 if 和 else 语句周围包含注释，请使用上面所示的结构。

### Switch

```
switch (something.state) {
case 0: {
    // Something..
    break;
}

case 1: {
    // Something..
    break;
}

case 2:
case 3: {
    // Something..
    break;
}

default: {
    // Something..
    break;
}
}
```

每个 case 应该用括号括起来。如果使用多个 case，它们应该位于不同的行。default case 应该始终是最后一个 case 并且存在。

### For

```
for (NSInteger x = 0; x < 10; x++) {
    // Do something..
}
```

```
for (NSString *key in dictionary) {
    // Do something..
}
```

使用整数进行迭代时，最好从 0 开始并使用 <，而不是从 1 开始并使用 <=。一般来说，应使用快速枚举。

### While

```
while (something < somethingElse) {
    // Do-something..
}
```

### Import

只要可行，请始终在头文件中使用 @class 而不是 #import，因为这可以带来适度的编译时性能提升。

因为 @class 指令减少了编译器和链接器查看的代码量，所以它是提供类名前向声明的最简单方法。因为它很基本，所以它避免了可能在导入导入其他文件的文件时出现的问题。如果一个类定义了另一个类的静态类型实例变量，并且它们的两个接口文件互相导入，那么这两个类都无法成功编译。

### Header Prefix

最好使用头文件前缀包含项目中大部分使用的框架。如果这些框架在头文件前缀中，则绝不应将其导入到项目源文件中。

例如，请考虑以下头文件前缀：

```
#ifdef __OBJC__
#import <Foundation/Foundation.h>
#import <UIKit/UIKit.h>
#endif
```

#import <Foundation/Foundation.h> 不应出现在头文件前缀之外的项目中。

### Properties

```
@property (nonatomic, retain) UIColor *topColor;
@property (nonatomic, assign) CGSize shadowOffset;
@property (nonatomic, retain, readonly) UIActivityIndicatorView *activityIndicator;
@property (nonatomic, assign, getter=isLoading) BOOL loading;
```

如果属性是 nonatomic，它必须放在第一位。下一个选择应该始终是 retain 或 assign，因为省略它会导致警告。如果给出了它，readonly 应该是下一个选择。在头文件中，绝不应提供 readwrite。只有在类扩展中才应使用 readwrite。最后应该是 getter 或 setter。Setter 应谨慎使用。

### Private Methods and Properties

### MyShoesTier.h

```
@interface MyShoesTier : NSObject {
    ....
}
@property (nonatomic, retain, readonly) MyShoe *shoe;
....
@end
```

### MyShoesTier.m

```
#import "MyShoesTier.h"

@interface MyShoesTier ()
- (void)_crossLace:(MyLace *)firstLace
    withLace:(MyLace *)secondLace;
@property (nonatomic, retain, readwrite) MyShoe *shoe;
@property (nonatomic, retain) NSMutableArray *laces;
@end

@implementation MyShoesTier

...

@end
```

因为如果命名类别添加或更改任何属性，则无法使用，所以私有方法应始终在类扩展中引入。
注意：上面的示例演示了读写属性的授权用法。

### Extern, Const, and Static

```
extern NSString *const kMyConstant;
extern NSString *MyExternString;
static NSString *const kMyStaticConstant;
static NSString *staticString;
```

### Naming

一般来说，所有内容都应带有 2-3 个字母的前缀。较长的前缀是允许的，但不推荐。

如果代码是特定于应用程序的，最好使用应用程序的特定名称作为类前缀。如果我们想在其他 App 或开源项目中使用代码，最好为前缀做一些与我们或我们公司独特的事情。

如果我们的公司是 Awesome Buckets，并且你有一个名为 Bucket Hunter 的应用程序，以下是一些示例：

```
ABLoadingView // Simple view that can use in other
applications
BHAppDelegate // Application specific-code
BHLoadingView // 'ABLoadingView' customized for Bucket Hunter application
```

### Enums

```
enum {
    Foo,
    Bar
};
```

```
typedef enum {
    SSLoadingViewStyleLight,
    SSLoadingViewStyleDark
} SSLoadingViewStyle;
```

```
typedef enum {
    SSHUDViewStyleLight = 9,
    SSHUDViewStyleDark = 13
} SSHUDViewStyle;
```

## 系统加固

系统加固是指一系列用于减少技术应用程序、系统、基础设施、固件及其他领域漏洞的工具、方法和最佳实践。系统加固的目的是通过删除潜在攻击渠道并压缩系统的攻击表面来降低安全风险。通过删除不必要的程序、功能、App、端口、权限、访问权限等，攻击者和恶意软件在我们的 IT 环境中建立立足点的可能性会降低。系统加固需要对整个公司的任何安全漏洞进行审计、识别、关闭和控制的系统性策略。

## 减少“攻击表面”的系统加固

“攻击表面”是黑客可以利用的技术中所有潜在故障和后门的总和。这些缺陷可以以多种方式表现出来，包括：

- 密码，包括默认密码和硬编码密码。
- 使用明文文件存储密码和其他凭据。
- 未修补软件和固件中的漏洞。
- 未正确配置的 BIOS、防火墙、端口、服务器、交换机、路由器或其他基础设施组件。
- 未加密的网络流量或静态数据。
- 特权访问控制不足或缺失。

## 系统加固的优势

系统加固需要持续工作；然而，这项投资将通过以下方式在整个业务中获得回报：

- 增强系统功能：由于应用程序和功能更少，操作错误、配置错误、不兼容和被攻击的风险更小。
- 安全性显著提高：攻击面越小，数据泄露、非法访问、系统被攻击或恶意软件的风险就越小。
- 简化合规性和审计性：由于程序和账户更少且环境不那么复杂，审计环境通常更可见且更易访问。

本章介绍了代码优化，其中讨论了系统加固、安全代码和编译时代码优化。

## 注意

- 1. 安全代码 Wiki

## 参考文献

- 1. [Xcode 构建优化：权威指南](https://flexiple.com/ios/xcode-build-optimization-a-definitive-guide/), 访问于 2022 年 5 月 14 日。
- 2. [Swift 和 Objective-C 的编译时代码优化](https://dmtopolog.com/code-optimization-for-swift-and-objective-c/), 访问于 2022 年 5 月 14 日。
- 3. [通过良好的编码实践提高构建效率](https://developer.apple.com/documentation/xcode/improving-build-efficiency-with-good-coding-practices), 访问于 2022 年 5 月 14 日。
- 4. [优化 Objective-C](https://www.informit.com/articles/article.aspx?p=1676715&seqNum=6), 访问于 2022 年 5 月 14 日。
- 5. [如何提升 Xcode 的编译时间和运行时间](https://betterprogramming.pub/improve-xcode-compile-and-run-time-8b88812c1718), 访问于 2022 年 5 月 14 日。
- 6. [COD 316 – 在 Objective-C 中创建安全的 iOS 代码](https://www.securityinnovation.com/course-catalog/creating-secure-ios-code-in-objective-c/), 访问于 2022 年 5 月 14 日。
- 7. [在 Objective-C 中创建安全的 iOS 代码](https://nics.cisa.gov/education-training/catalog/security-innovation/creating-secure-ios-code-education-objective-c), 访问于 2022 年 5 月 14 日。
- 8. [Objective-C 运行时安全与混淆](https://kolinlurst.github.io/lessons/2013/12/12/secure-coding-in-iOS), 访问于 2022 年 5 月 14 日。
- 9. [Objective-C](https://securecode.wiki/docs/lang/objectivec/), 访问于 2022 年 5 月 14 日。





## 评估

Objective-C 编程语言是一种通用的、面向对象的编程语言，它通过 Smalltalk 风格的消息传递扩展了 C 编程语言。在 Swift 推出之前，它是 Apple 用于 OS X 和 iOS 操作系统及其相应应用程序编程接口（API）：Cocoa 和 Cocoa Touch 的主要编程语言。Objective-C 编程语言创建于 20 世纪 80 年代初。它被选为 NeXT 的 NeXTSTEP 操作系统的主要编程语言，OS X 和 iOS 继承自该系统。不使用 Cocoa 或 Cocoa Touch 库，或使用可移植到其他平台或可在其他平台上重新实现的组件的可移植 Objective-C 应用程序，也可以构建为 GNU 编译器集合（GCC）或 Clang 支持的任何系统。

Objective-C “实现”软件文件通常具有 .m 文件扩展名，但 Objective-C “头文件/接口”文件具有 .h 文件扩展名，与 C 头文件相同。Objective-C++ 文档的文件扩展名为 .mm。

Objective-C 主要由 Brad Cox 和 Tom Love 在其公司 Stepstone 于 20 世纪 80 年代初开发。两人均于 1981 年在 ITT 公司的编程技术中心接触了 Smalltalk。Objective-C 的最初工作可追溯到大约那个时期。

1986 年，Cox 在其著作《面向对象编程：进化视角》（Object-Oriented Programming, An Evolutionary View）中首次介绍了 Objective-C。尽管他谨慎地指出，可重用性问题不仅仅涉及语言本身，但 Objective-C 常与其他语言的特性进行比较。1988 年，该语言获得授权，NeXTSTEP 代码库随之构建。

Apple Computer 在 1996 年收购 NeXT 后，在其新操作系统 Mac OS X 中采用了 OpenStep。这包括 Objective-C、Project Builder、NeXT 的基于 Objective-C 的开发者工具以及 Interface Builder，即其界面设计工具（这两者现已合并为一个 Xcode 应用程序）。

Apple 当前 Cocoa API 的大部分是基于 OpenStep 接口对象构建的，它是当今使用最广泛的最重要的 Objective-C 开发环境。

Apple 于 2014 年 WWDC 上推出的 Swift 被描述为“没有 C 的 Objective-C”。Objective-C 编程语言拥有悠久的历史。尽管在大部分时间里它一直是一种小众语言，但 iPhone 的问世使其迅速走红：Objective-C 于 2012 年 1 月被评为 2011 年 TIOBE 编程语言奖的获奖者。该奖项授予过去 12 个月使用量增长最高的语言；2011 年，Objective-C 在索引上从第八位跃升至第五位。

Objective-C 的起源可追溯至国际电话电报公司（ITT）的一个部门，Tom Love 和 Brad Cox 在那里致力于提高程序员的生产力。1981 年，Byte 杂志的一期特刊介绍了 Smalltalk，这是一种由 Alan Kay 及其在施乐 PARC 的同事创建的突破性新编程语言。Smalltalk 引入了一种全新的程序开发构思方式，Kay 将其称为“面向对象”。程序不再是编写一组接受数据作为输入的操作（“过程”），而是围绕数据本身重新定向，数据被组织为“对象”。Smalltalk 将程序设想为对象集合，这些对象会交换消息，从而调用“方法”（执行操作）。被调用的方法是“动态”选择的，即在程序执行期间选择。Smalltalk 应用程序可以根据人类输入实时自行编辑。

Objective-C 已存在 35 年，比许多当前的 macOS 和 iOS 软件开发人员还要年长。Swift 于 2014 年首次亮相，正在迅速获得势头并从市场上取代 Objective-C。观察表明，App Store 中约一半最受欢迎的应用程序是用 Swift 创建的，仅 5 年就实现了显著增长。

价值百万美元的问题是，开发人员是否应该为新的 iOS 项目考虑 Objective-C，还是从一开始就选择 Swift。让我们来看看 Objective-C 的现状。

首先，从未听说过 Apple 关于弃用 Objective-C 支持的任何官方消息，甚至没有可能停止支持的日期。大量用 Objective-C 编写的代码仍在维护中，许多流行的应用程序都是用这种语言构建的。请考虑：谁会仅仅为了这个目的而承诺将所有这些应用程序转移到另一种语言？想象一下，这样一个项目需要多少时间和金钱，却没有明显的回报。

因此，我们可以得出结论，Objective-C 在可预见的未来将继续存在。Objective-C 程序员可以放心，他们的才能将继续受到需求。随着新应用程序和年轻开发人员选择学习该语言，情况有所不同。

# Objective-C 与 Swift 的比较

让我们分析 Objective-C 与 Swift 的对比情况，以及什么可能会在这件事上左右决策，以确定将其作为新 iOS App 项目的语言是否是一个明智的主意。

让我们进一步深入探讨 Objective-C 与 Swift 之间的差异。

- Objective-C 的性能由于运行时代码编译而迟缓。根据 Apple 的官方发布，Swift 的效率比 Objective-C 高 2.6 倍。
- Objective-C 从 C 继承了其代码结构，因此具有包含多个特殊符号的语法，相当困难。另一方面，Swift 类似于普通英语，使其学习曲线比 Objective-C 更简单。
- 代码安全性的主要区别在于 Objective-C 和 Swift 如何处理空指针。Objective-C 中的空指针不会导致应用程序崩溃，这使得识别和修复变得困难。然而，在 Swift 中，空指针会导致容易识别的崩溃。总体而言，Objective-C 应用程序可能比 Swift 应用程序包含更多隐藏问题。
- Objective-C 要求维护两个代码文件：时间和精力。使用 Swift，我们需要维护一个单一代码文件，减少所需的时间和人力。
- Objective-C 通常比 Swift 需要更多的代码行数。
- Objective-C 不支持动态库，而是使用静态库。它们更笨重，阻碍应用程序性能。Swift 使用动态库，减小整个应用程序的大小，并提高其性能和速度。

| 序号 | Swift | Objective-C |
| :--- | :--- | :--- |
| 01. | Swift 是一种高级、通用的编程语言，优先考虑安全性和速度。 | Objective-C 是一种通用编程语言，被视为 C 编程语言的超集。它是为了提供面向对象特性而创建的。Brad Cox 和 Tom Love 在其公司 Stepstone 创建了它。 |
| 02. | Chris Lattner 与 Apple 的其他程序员共同创建了它。 | 该语言受 C 和 Smalltalk 启发。 |
| 03. | 它受 Objective-C、Rust、Ruby 和 Python 影响。 | Objective-C 最初于 1984 年推出。 |
| 04. | Swift 首次出现于 2014 年。 | Objective-C 的类型是动态的。 |
| 05. | Swift 类型是静态的。 | Objective-C 的许可证是通用公共许可证。 |
| 06. | Swift 是一个开源的、Apache 许可的项目。 | 结构体和类都存在。 |
| 07. | 它只有类。 | Objective-C 是以 Smalltalk 通信功能为目标创建的。 |
| 08. | 它是为开发 iOS、Mac、Apple TV 和 Apple Watch 应用程序而构建的。 | 在 Objective-C 中，多态性在编译时立即存在。 |
| 09. | Swift 中的多态性不直接存在。 | 它使用 YES 和 NO 值，以及 BOOL。 |
| 10. | 它使用 true 和 false 值。 | Objective-C 的模板比 Swift 少 |
| 11. | Swift 的模板类型比 Objective-C 多。 | |

## Objective-C 的优势

- 该语言是作为当前 C 编译器的预处理器 GCC 包构建的。
- C++ 与 Objective-C 更兼容。
- Objective-C 更稳定。
- Objective-C 中私有 API 的使用被简化。

## Objective-C 的劣势

- 与 C++ 相反，Objective-C 不支持运算符重载。
- Objective-C 的原始版本不支持垃圾回收，但仍然使用基于 C 的运行时，这增加了应用程序的大小。





- 由于它基于 C 编译器，因此需要一个头文件才能正常工作。
- Objective-C 是一种相当复杂的语言，考虑到它的历史悠久，这是可以预料的。

## 是否应该选择 Objective-C？

可以看出，即使是对两种语言主要特性的粗略比较也表明 Swift 优于 Objective-C。此外，Objective-C 相对于 Swift 的最后几个优势之一最近也已被消除。

Swift 5 是该编程语言的最新版本，具有 ABI 稳定性，这是实现卓越性能和安全性的重要一步。直到最近，Swift 缺乏 ABI 稳定性一直是一个重大问题，但现在已得到解决。

随着最新版本 Swift 的发布，Apple 正在推动开发者将其用于未来的 iOS 应用程序。这种年轻的语言相对于更古老、更苛刻的 Objective-C 具有许多独特优势，因此这是合理的。

## 为什么我们应该在 2022 年学习 Objective-C？

大多数 macOS、Xcode 和 iOS 内核代码都是用 C 和 C++ 编写的。由于 Objective-C 官方上并非一种编程语言，而是纯 C 的一个巨大预处理器，因此它与它们“契合”得相当好。

Objective-C 是 Apple 整个生态系统的基础。Swift 主要建立在其之上。因此，有必要了解这个“基础”，以便从内部理解系统的工作原理，以及 Swift 为何呈现和运作的方式。

例如，Objective-C 有助于理解，并非所有 NSProxy 对象都是 NSObject，以及 Int、NSInteger 和 NSNumber 之间的区别。此外，还包括 Swizzling 的工作原理、什么是 Selector、响应者链如何运作等。这些在 Swift 中被高度封装和抽象，因此不易察觉。

此外，像任何 C 语言一样，Objective-C 有助于理解语言、链接、指针和内存的基础知识。

## Objective-C 仍在开发中使用

首先，似乎每个持续超过 2–3 年的项目都包含 Objective-C 代码。它可能至少是一个隐藏的层，被依赖且不真正融入共同代码库，但它存在并需要定期维护：修复错误和添加功能。

虽然某些应用程序无法用 Swift 重建，但这样做会涉及公司或客户都不愿意花费的时间和金钱。因此，Objective-C 代码库正在扩大。

第三，如果需要进行复杂的网络、内存和设备资源工作，则会使用比 Swift 抽象级别更低的语言。根据所需的抽象程度，可能是 Objective-C、Objective-C++，或者仅仅是 C 和 C++。

## 对于某些任务，Swift 比 Objective-C 更复杂

Swift 问题解决可能既乏味又棘手：使用长期存在的 Objective-C 替代方案更方便。

首先，我们讨论内存管理：要将消息插入未授权内存，必须主动控制内存管理或线程。让我们来看一些示例。

内存分配、直接处理指针和链接等，都是 Objective-C 纯粹“C 风格”方面的示例。因此，使用 Objective-C，当您需要非常小心地处理内存时（例如处理音频和视频流时），可以温和地优化程序并提高速度和内存估算。在 Swift 中编程时，必须使用 ARC（尽管这里也有一些技巧）。

此外，ARC 无法解决多个问题，例如对象的生命周期。假设有一个 14 分钟的语音邮件。客户已经听了 12 分钟，它们“耗尽”了整个 RAM。在 Objective-C 中，可以在指针和字节级别轻松清除它们，只保留当前分钟和前两秒。而在 Swift 中，这需要高度抽象和大量代码（或通过 Swift 接口使用 Objective-C 技巧）。

C++ 也用于创建实现视频或图像识别、计算机视觉和加密计算的库。通过 Swift 与它们连接是复杂、昂贵且耗时的。通常，在 Objective-C 中构建头文件、编写几个方法作为良好的封装器并立即引用它们更简单。当连接第三方库时，这种情况很常见。

## Objective-C 语言特性

我们应该熟悉阅读 Objective-C 代码并在脑海中理解运行时的工作原理。本节更详细地考察语言及其语义；它解构了我们基于直觉构建的心理模型，并揭示了构成 Objective-C 的原则。

## 强引用和弱引用

Objective-C 编程的很大一部分涉及处理运行时代码对对象的引用以及对象之间相互持有的引用。在引入 ARC 之前，Objective-C 在 iOS 上使用手动内存管理，在 OS X 上使用垃圾回收。这两种策略都有其优缺点。现在它采用 ARC，结合了两种方法中最有利的元素。

自动引用计数（ARC）是一种编译时系统，在构建代码时将手动内存管理调用插入代码中。编译器非常智能，ARC 代码经过良好优化。虽然 ARC 使开发者摆脱了编写手动内存管理代码，但它无法像垃圾回收机制那样打破引用循环。因此，开发者必须指示编译器如何防止引用循环。

当一个项目不再接收强引用时，它会被释放。如果它是另一个对象的最后一个强引用对象，该项目也会被释放。图示展示了一个引用循环。

![](img/71198cb7d44aaff73322e67f971b537e_285_0.png)

引用循环。

在对象 C 被释放之前，对象 A 无法被释放；只要对象 B 保持强引用，对象 C 就不会被释放。在对象 A 被释放之前，对象 B 永远不会被释放。这是一个引用循环，会导致应用程序出现内存泄漏。

在下图中，对象 C 和对象 A 之间的强连接（由实线表示）已被弱连接（由虚线表示）所取代。

![](img/71198cb7d44aaff73322e67f971b537e_286_0.png)

打破引用循环。

弱引用不会阻止对象被释放。因此，对象 A、对象 B 和对象 C 将按此顺序被释放。

如果我们有 C 或 C++ 经验，可能会认识到弱引用的问题。如果一个对象可能被释放，而我们持有对它的弱引用，可能会产生悬空指针。使用针对 iOS 5 和 OS X 10.7 编译的 ARC 时，对象的弱引用在释放时会变为 null；这些被称为零化弱引用。

iOS 4 和 OS X 10.6 不支持用于标识弱引用的 weak 关键字。因此，必须使用 unsafe_unretained 来代替。正如其名称所示，依赖 unsafe_unretained 对象的引用是有风险的。只要我们了解这一限制，我们创建的应用程序代码应该是安全的。

让我们快速探索各种 Objective-C 变量。局部变量属于其封闭作用域（简单来说：周围的一对花括号），并且仅在该作用域执行期间可访问。此外，还有实例变量，它们在对象实例被释放前一直有效。

局部变量和实例变量默认都是强引用。使用 @property 指令声明的属性默认也是强引用。weak 关键字（或在声明属性时，限定符列表中的 weak 关键字）用于将变量标记为弱引用。

编译器根据方法名称确定如何从方法返回对象。Alloc、copy、init、mutableCopy 和 new 方法返回将所有权传递给调用过程的对象。所有其他方法



返回对象而不转移所有权。编译器使用此命名约定来插入相关的内存管理代码。

```
id instanceVariable;
...
-(void)performLongRunningTask
{
//ARC transfers ownership from copy to local variable
id obj = [someObject copy];

//ARC makes new strong reference to obj
id anotherObj = obj;

//Transferring to instance variable does not require
//any memory management code
//instanceVariable is strong and init returns strong reference
instanceVariable = [[SomeObject alloc] init];

} //anotherObj goes out of the scope, and its reference is removed
```

ARC 使用许多优化来尽量减少不必要的内存管理代码，因此此处的代码并非幕后发生情况的精确反映。尽管如此，作为开发者，你应该建立这样的心智模型。

通常，强引用和弱引用分别表示“拥有”和“被拥有”。当一个项目持有另一个对象时，它使用强引用。如果一个项目被另一个对象拥有，并且持有对其所有者的引用，则该引用为弱引用。这并非适用于所有引用的充分推理，但它是记住 Objective-C 内存管理原则的有用方法。

作为具体示例，让我们来看看 NSArray。数组对其包含的每个元素持有强引用。我们可以将数组视为这些对象的所有者，即使其他对象也可能拥有它们。

Objective-C 中的委托模式提供了进一步的说明。委托是使用松散耦合回调的典型技术，尤其在用户界面程序中。iOS 中委托的典型示例是 UITableViewDataSource 协议。视图控制器拥有的表格视图必须知道向用户展示什么。视图控制器必须将此信息发送到表格视图。

```
@property(nonatomic, strong) UITableView *tableView;
```

![](img/71198cb7d44aaff73322e67f971b537e_288_0.png)

```
@property(nonatomic, weak) id<UITableViewDataSource> dataSource;
```

UITableViewDataSource 中的弱引用。

## Objective-C：异常和错误

在 Objective-C 程序运行时，可能会发生两种错误。意外错误是“严重”的编程错误，会导致程序提前终止。这些被称为异常，因为它们表示软件中罕见的情况。另一方面，Objective-C 中的预期错误在程序执行过程中自然发生，可用于评估活动的成功与否。这些被称为错误。

我们还可以将异常和错误的对比视为区分其目标受众。通常，异常用于通知程序员出现问题，而错误则通知用户请求的操作未能完成。

![](img/71198cb7d44aaff73322e67f971b537e_288_1.png)

异常和错误的控制流。

例如，尝试访问不存在的数组索引是异常（编程错误），但无法打开文件是错误（用户错误）。在前一种情况下，程序流程中出了严重问题，应该在异常后立即关闭。在后一种情况下，我们希望通知用户文件无法打开，并可能要求他们重试该操作，但没有理由让软件在错误后无法继续运行。

## 异常处理

Objective-C 异常处理功能的主要优势是将错误检测与错误处理隔离开来。当一段代码检测到异常时，它可以将异常“抛出”到最近的错误处理块，该块可以“捕获”并正确处理特定错误。从随机位置抛出异常的能力避免了需要持续检查参与给定任务的每个函数的成功或失败通知，@try、@catch() 和 @finally 用于捕获和处理异常，而 @throw 用于抛出异常。如果你在 C# 中处理过异常，应该熟悉这些异常处理结构。

必须意识到，Objective-C 中的异常相当缓慢。因此，其使用仅限于检测严重的编程缺陷，而不用于基本控制流。如果你试图确定在预期问题（例如，加载文件失败）发生时该怎么办，请参阅“错误处理”部分。

## NSException 类

NSException 类或其子类的实例表示异常。这是封装有关异常的所有相关信息的简单方法。异常的三个特征如下：

- name – 唯一标识异常的 NSString 实例。
- reason – 以人类可读格式描述异常的 NSString 实例。
- userInfo – 包含有关异常的应用程序特定数据的 NSDictionary 实例。

Foundation 框架定义了多个定义“标准”异常名称的变量。这些字符串用于确定捕获的异常类型。

我们还可以使用 initWithName:reason:userInfo: 初始化方法构建带有自定义数据的新异常对象。自定义异常对象可以使用后续部分详述的相同技术进行捕获和抛出。

## 创建异常

让我们先看看程序的默认异常处理行为。当我们尝试访问 Objective-C 中不存在的索引时，NSArray 的 objectAtIndex: 函数会抛出 NSRangeException（NSException 的子类）。因此，如果我们请求仅包含三个元素的数组中的第十个项目，我们将有一个可供处理的异常：

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {

        NSArray *crew = [NSArray arrayWithObjects:
                         @"Shave",
                         @"Lywood",
                         @"Frank", nil];

        // throw an exception.
        NSLog(@"%@", [crew objectAtIndex:10]);

    }
    return 0;
}
```

当遇到未捕获的异常时，Xcode 会停止应用程序并显示导致问题的行。

```
NSLog(@"%@", [crew objectAtIndex:10]); thread1: signal SIGABRT
```

## 捕获异常

任何可能导致异常的代码都应放置在 @try 块中以进行管理。然后使用 @catch() 指令捕获特定异常。如果需要运行任何清理代码，可以在 @finally 块中执行。以下示例说明了所有三个异常处理指令：

```
@try {
    NSLog(@"%@", [crew objectAtIndex:10]);
}
@catch (NSException *exception) {
    NSLog(@"Caught an exception");
    // We will just silently ignore exception.
}
@finally {
    NSLog(@"Cleaning-up");
}
```

[crew objectAtIndex:10] 消息导致软件抛出 NSRangeException，由 @catch() 命令捕获。实际的异常处理发生在 @catch() 子句内。在此示例中，我们只是显示一条描述性错误通知，但在其他情况下，我们可能需要创建代码来解决问题。

当在 @try 块中检测到异常时，程序会转到匹配的 @catch() 块，从而阻止异常后的任何代码执行。如果 @try 块需要清理（例如，如果它打开了一个文件，则需要关闭它），这会带来问题。@finally 块解决了这个问题，因为无论是否抛出异常，其执行都有保证。这使其成为解决 @try 块中任何未决问题的理想位置。

在 @catch() 指令之后，括号允许你指定要捕获的异常类型。在此示例中，异常是 NSException，即基本异常类。但是，异常可以是任何类型，而不仅仅是 NSException。例如，以下 @catch() 指令将处理通用对象：

```
@catch (id genericException)
```

## 抛出异常

当在我们的代码中检测到异常情况时，我们会创建一个 NSException 实例并用必要的详细信息填充它。然后，使用适当命名的 @throw 指令抛出它，导致最近的 @try/@catch 块处理它。





以下示例创建一个用于在定义区间内生成随机整数的函数。如果调用者提供了不合适的区间，该函数会抛出自定义错误。

```
#import <Foundation/Foundation.h>

int generateRandomInteger(int minimum, int maximum) {
    if (minimum >= maximum) {
        // Create exception.
        NSException *exception = [NSException
exceptionWithName:@"RandomNumberIntervalException"
               reason:@"*** generateRandomInteger(): "
"maximum parameter not greater than minimum parameter"
               userInfo:nil];
        // Throw exception.
        @throw exception;
    }
    // Return a random integer.
    return arc4random_uniform((maximum - minimum) + 1) + minimum;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int result = 0;
        @try {
            result = generateRandomInteger(0, 10);
        }
        @catch (NSException *exception) {
            NSLog(@"Problem!!! Caught exception: %@", [exception name]);
        }
        NSLog(@"The Random Number is: %i", result);
    }
    return 0;
}
```

这段代码不会抛出错误，因为它向 generateRandomInteger() 提供了有效的区间 (0, 10)。将区间更改为类似 (0, -10) 的值，我们就能看到 @catch() 块的实际效果。当框架接收到异常时，底层发生的情况如下（例如，NSArray 引发的 NSRangeException）。

我们也可以重新抛出已捕获的异常。如果我们希望在异常发生时收到通知，但又不想自行处理，这非常方便。我们可以方便地省略 @throw 指令的参数：

```
@try {
    result = generateRandomInteger(0, -10);
}
@catch (NSException *exception) {
    NSLog(@"Problem! Caught exception: %@", [exception name]);
}

// Re-throw current exception.
@throw
}
```

捕获的异常随后会被传递给下一级更高的处理程序，在此例中即顶层异常处理程序。这将显示我们 @catch() 块的输出以及标准的“由于未捕获异常而终止程序...”消息，随后程序会突然关闭。

@throw 指令不仅限于 NSException 对象；它可以抛出任何内容。下面的示例抛出的是 NSNumber 对象，而不是标准异常。另外，请观察如何在 @try 块之后跟随多个 @catch() 语句来针对不同对象：

```
#import <Foundation/Foundation.h>
int generateRandomInteger(int minimum, int maximum) {
    if (minimum >= maximum) {
    // Generate number using the "default"
    interval.
    NSNumber *guess = [NSNumber
    numberWithInt:generateRandomInteger(0, 10)];
```
// Throw number.
@throw guess;
}
// Return random integer.
return arc4random_uniform((maximum - minimum) + 1) + minimum;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int result = 0;
        @try {
            result = generateRandomInteger(30, 10);
        }
        @catch (NSNumber *guess) {
            NSLog(@"Warning: Used default interval");
            result = [guess intValue];
        }
        @catch (NSException *exception) {
            NSLog(@"Problem! Caught exception: %@", [exception name]);
        }

        NSLog(@"The Random Number: %i", result);
    }
    return 0;
}
```

generateRandomInteger() 试图在指定的“默认”边界之间创建一个新整数，而不是生成 NSException 对象。该示例演示了如何将 @throw 与各种对象一起使用，但这并非理想的应用架构，也不是 Objective-C 异常处理设施最高效的用法。如果我们确实想要使用抛出的值，如前面的代码所示，使用 NSError 进行简单的条件检查会更好，如下一节所述。

此外，Apple 的几个核心框架预期会抛出 NSException 对象，因此在与标准库集成时请谨慎。

## 错误处理

错误旨在提供一种高效且简便的方法来判断某项活动是否成功，而异常旨在在出现问题时提醒程序员。与异常不同，错误旨在用于常规控制流语句中。

## NSError 类

错误与异常之间唯一的相似之处在于它们都作为对象实现：NSError 类包含指示错误所需的所有信息：

- code – 一个 NSInteger，为错误提供唯一标识。
- Domain – 一个 NSString 实例，定义错误的域（将在下一节中详细说明）。
- userInfo – 一个 NSDictionary 实例，包含有关问题的应用程序特定数据。这比 NSException 的 userInfo 字典使用频率高得多。

除了这些基本特性外，NSError 还包含许多有助于显示和处理错误的变量。这些都是前面列表中 userInfo 字典的快捷方式。

- localizedDescription – 一个 NSString，包含错误的完整说明，通常包括失败原因。此内容通常通过警告面板显示给用户。
- localizedFailureReason – 一个 NSString，提供错误原因的独立说明。仅用于希望将错误原因与完整说明分开的客户。
- recoverySuggestion – 一个 NSString，向用户提供从错误中恢复的说明。
- localizedRecoveryOptions – 一个 NSArray，包含错误对话框按钮的标题。如果此数组为空，则显示一个用于关闭警告的单个 OK 按钮。
- helpAnchor – 一个 NSString，在警告面板中按下帮助锚点按钮时显示。

与 NSException 类似，可以使用 initWithDomain:code:userInfo 函数用特定数据初始化 NSError 对象。

## 错误域

错误域本质上是错误代码的命名空间。代码在单个域内必须唯一，尽管它们可能与不同域中的代码重叠。除了避免代码冲突外，域还提供了问题来源的信息。NSMachErrorDomain、NSOSIXErrorDomain、NSOSStatusErrorDomain 和 NSCocoaErrorDomain 是四个主要的内置错误域。NSCocoaErrorDomain 包含 Apple 大多数标准 Objective-C 框架的错误代码；但是，某些框架定义了自己的错误（例如，NSXMLParserErrorDomain）。

如果需要为您的库和应用生成新的错误代码，应始终将其添加到您的错误域中；绝不要扩展任何预定义的错误域。创建我们自己的域是一项简单的任务。因为域只是字符串，我们需要指定一个与应用中其他任何错误域都不冲突的字符串常量。Apple 建议域使用 com.<company>.<project>.ErrorDomain 的形式。

## 检测错误

没有专门用于处理 NSError 对象的语言结构（尽管几个内置类旨在处理它们）。它们旨在与在成功时返回对象、失败时返回 nil 的函数一起使用。以下是捕获错误的标准方法：

- 声明一个名为 NSError 的变量。它不需要分配或初始化。
- 将此变量作为双指针传递给可能出错的函数。如果出现问题，函数将使用此引用记录错误相关信息。
- 检查函数的返回值以判断成功或失败。如果操作不成功，我们可以使用 NSError 来处理或显示问题。

函数通常不会返回 NSError 对象；相反，如果成功则返回预期结果，否则返回 nil。始终使用函数的返回值来发现问题；绝不要使用 NSError 对象的存在或不存在来判断操作是否成功。错误对象旨在描述可能的错误，而不是指示是否发生了错误。

首先，我们创建一个指向 ~/Desktop/SomeContent.txt 的文件路径。然后，我们构建一个 NSError 引用并将其提供给 stringWithContentsOfFile:encoding:error: 方法，以记录加载文件时出现的任何问题。我们发送了一个对“错误指针”的引用，这表明该函数正在请求指向指针的指针（即双指针）。这使该方法能够将其内容提供给变量。最后，我们检查返回值（而不是错误变量的存在与否）来确定 stringWithContentsOfFile:encoding:error: 是否成功。如果成功，我们可以使用 content 变量的值；否则，我们使用错误变量来显示出了什么问题的信息。

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // Generate desired file path.
        NSString *filename = @"SomeContent.txt";
        NSArray *paths =
        NSSearchPathForDirectoriesInDomains(
        NSUserDomainMask, YES
        );
        NSString *desktopDir = [paths
        objectAtIndex:0];
        NSString *path = [desktopDir
        stringByAppendingPathComponent:filename];
        // Try to load the file.
        NSError *error;
        NSString *content = [NSString
        stringWithContentsOfFile:path
        encoding:NSUTF8StringEncoding
        error:&error];
    }
}
```





```
// Check if it is worked.
if (content == nil) {
    // Some kind of the error occurred.
    NSLog(@"The Error loading file %@!",
    path);
    NSLog(@"Description: %@", [error localizedDescription]);
    NSLog(@"Reason: %@", [error localizedFailureReason]);
} else {
    // Content loaded successfully.
    NSLog(@"Content-loaded!");
    NSLog(@"%@", content);
}
return 0;
}
```

这段代码很可能会导致错误，因为 ~/Desktop/SomeContent.txt 文件在我们的计算机上不存在。请在桌面上创建一个 SomeContent.txt 文件，以便加载成功。

## 自定义错误

我们可以通过获取 NSError 对象的双重引用并用您的数据填充它来设置自定义错误。请记住，您的函数或方法应根据其成功与否返回对象或 nil（不要返回 NSError 引用）。

以下示例使用错误而非异常来处理传递给 generateRandomInteger() 方法的错误参数。请注意，**错误** 是双指针，允许我们在方法内部初始化基础值。使用 if (error!= NULL) 验证用户是否提供了真实的 **错误** 参数至关重要。这是在生成错误的函数中执行的操作。由于 **错误** 参数是双指针，**错误** 参数可以为基础变量赋值。同样，我们使用返回值（if (result == nil)）而不是错误变量来检查错误。

```
#import <Foundation/Foundation.h>
NSNumber *generateRandomInteger(int minimum, int maximum, NSError **error) {
    if (minimum >= maximum) {
        if (error != NULL) {
            // Create error.
            NSString *domain = @"com.MyCompany.RandomProject.ErrorDomain";
            int errorCode = 4;
            NSMutableDictionary *userInfo =
            [NSMutableDictionary dictionary];
            [userInfo setObject:@"The Maximum parameter is not greater than minimum parameter"
            forKey:NSLocalizedDescriptionKey];
        }
        // Populate the error reference.
        *error = [[NSError alloc] initWithDomain:domain
        code:errorCode
        userInfo:userInfo];
        return nil;
    }
    // Return random integer.
    return [NSNumber numberWithInt:arc4random_uniform((maximum - minimum) + 1) + minimum];
}
```

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSError *error;
        NSNumber *result = generateRandomInteger
        (0, -10, &error);
        if (result == nil) {
            // Check to see what went wrong.
            NSLog(@"An error occurred!");
            NSLog(@"Domain: %@ Code: %li", [error domain], [error code]);
            NSLog(@"Description: %@", [error localizedDescription]);
        } else {
            // Safe to use returned value.
            NSLog(@"The Random Number: %i", [result intValue]);
        }
    }
    return 0;
}
```

NSError 的 localizedDescription、localizedFailureReason 和相关属性存储在其 userInfo 字典中，使用 NSLocalizedDescriptionKey、NSLocalizedFailureReasonErrorKey 等特殊键。因此，要描述问题，我们只需将一些字符串添加到相应的键中，如前示例所示。

通常，我们应为特定的错误域和代码提供常量，以确保类之间的一致性。

# Objective-C 语言的特性

以下是我认为使 Objective-C 成为一种强大且令人愉快的编程语言的因素简要列表。

## 类即对象

Objective-C 中的每个类都是由运行时自动生成和处理的元类的实例。可以创建类方法、将类作为参数传递、将其存储在集合中等。我们只需向要实例化的 Objective-C 类发送消息即可生成实例。无需重新设计“工厂”系统。语言级别不需要特定的构造函数机制。这有助于保持语言的简单和高效。

此外，元类也是对象！

## 动态类型

类似于 Ruby、Python、Smalltalk 和 Groovy……这非常有益，因为我们并不总是事先知道运行时对象会是什么。在 Objective-C 中使用动态类型非常简单。例如，这定义了一个可以存储对象引用的变量：

```
id myObject ;
```

## 可选静态类型

尽管如此，Objective-C 也支持静态类型。两全其美。

这定义了一个可以存储 NSView 类型或其子类对象引用的变量：

```
NSView *myObject;
```

## 分类

分类允许我们设计新方法并将其添加到我们不知道源代码的类中（例如 Apple 提供的标准 Cocoa 类）。这有助于在无需子类化的情况下扩展类。对于将现有类调整为我们想要使用或构建的框架的规范，这非常有帮助。

## 消息发送

我们通过消息与对象进行通信。通常，消息的接收者有一个与消息直接对应的方法（即，具有相同的名称，或在 Objective-C 术语中，相同的选择器）。在这种情况下，将调用该方法。不过，这不是唯一可能的结果。对象还可以通过将消息转发给另一个对象、广播到多个对象、对其进行内省、应用自定义逻辑等方式来处理消息。

## 表达消息的语法

Objective-C 的消息模式类似于带有空格（冒号前缀）的自然语言短语。当我们创建代码向对象传达消息时，我们用实际数据填空以形成连贯的语句。这种表达消息源自 Smalltalk，使代码极具表现力。

例如，向有序集合发送消息，请求它在索引 10 处插入指定项目：

```
[myCollection insert:myObject atIndex:10]
```

消息发送表达式可以被解释为一个句子，主语是接收者，消息是句子的其余部分（例如，我们希望接收者执行的操作）：“myCollection insert myObject at index 10。”

## 内省

对象内省很简单。例如，我们可以使用以下语法询问对象的类：

```
[myObject class]
```

确定对象是否包含方法“foo”：

```
[myObject respondsToSelector:@selector(foo)]
```

请求对象方法“foo”的签名。

```
[myObject methodSignatureForSelector:@selector(foo)]
```

询问一个类是否是另一个类的子类：

```
[class1 isSubclassOfClass:class2]
```

## 动态运行时

Objective-C 具有动态运行时。它允许在运行时创建消息、动态创建类、动态向现有类添加方法、修改方法实现等。

## 自动垃圾回收

自动垃圾回收器在其线程上与应用程序代码同时工作。它采用分代方法，通过专注于更可能包含垃圾的内存区域来提高效率。它适用于对象和使用 NSAllocateCollectable() 方法及等效技术分配的原始 C 内存块。malloc() 按预期工作，使我们能够访问回收器不维护的内存。

垃圾回收器是一项可选服务；如果我们不希望使用它，应用程序可以改为依赖引用计数机制。该系统有一种用于延迟释放的创新方法，可显著减少手动引用计数的工作量。

请注意，撰写本文时，iPhone 不支持自动垃圾回收器。

## 内部 C

Objective-C 编程语言是 C 编程语言的面向对象扩展，也是 C 的超集。这意味着 C 的原始功能可访问，并且可以直接使用 C 库（有很多！）。此外，这在语言和操作系统之间提供了共生链接，因为 Mac OS X 是一种 UNIX 系统，主要用 C 编写，高级部分则用 Objective-C 编写。

## C++ 通用

Objective-C 不仅仅是 C 的超集，还可以解释和执行 C++ 代码。在此设置中，该语言称为 Objective-C++，允许混合 Objective-C 和 C++ 代码语句。它还允许直接使用 C++ 库。

## 简单性

Objective-C 受 Smalltalk 启发的对象系统倾向于简单性。许多倾向于使语言变得困难的特性（模板、重载、多重继承等）在 Objective-C 中缺失，它通过利用其动态特性提供了更简单的编程范式。

## 访问 Apple 的产品

通过 Objective-C，Mac OS X 的每个新版本，现在还有 iPhone OS，都加载了可直接从 Objective-C 访问的激动人心的新功能。这使得使用 Objective-C 更加愉快。

## 使用 Objective-C 文件

在 Objective-C 中，我们在《使用 Objective-C 处理目录》中查看了 NSFileHandle、NSFileManager 和 NSData Foundation Framework 类。我们特别考察了 NSFileManager 类如何允许我们在 Objective-C 中与目录交互。本章从处理目录进展到利用这三个类处理文件的具体细节。

## 获取 NSFileManager 引用

首先，我们必须回顾获取引用以创建 NSFileManager 类实例所需的流程。




defaultManager用于创建类的实例。例如：获取NSFileManager对象实例：

```
NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
```

## 检查文件是否存在

NSFileManager类具有一个fileExistsAtPath实例方法，用于确定特定文件是否已存在。该方法接受一个提供文件路径的NSString对象作为输入，并返回布尔值YES或NO，指示该文件是否存在：

```
NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
if ([filemgr fileExistsAtPath: @"/tmp/myfiles.txt"] == YES)
    NSLog (@"The File is exists");
else
    NSLog (@"The File does not found");
```

## 比较两个文件的内容

contentsEqualAtPath函数用于比较两个文件的内容是否相等。该方法接受要比较的两个文件的路径作为参数，并返回布尔值YES或NO，指示文件内容是否匹配：

```
NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
if ([filemgr contentsEqualAtPath: @"/tmp/myfiles.txt"
andPath: @"/tmp/sales.txt"] == YES)
    NSLog (@"The File contents is match");
else
    NSLog (@"File contents don't match");
```

## 在Objective-C中检查文件是否可读、可写、可执行和可删除

大多数操作系统都包含某种形式的文件访问控制。这些通常以属性的形式存在，用于控制每个用户或用户组对文件的访问程度。因此，不能保证我们的软件一定有权读取或写入某个文件，也不能保证拥有删除或执行该文件所需的权限。使用isReadableFileAtPath、isWritableFileAtPath、isExecutableFileAtPath和isDeletableFileAtPath方法是确定应用程序是否拥有某项访问权限的最简单方法。每个方法接受一个文件路径作为单个输入，并返回布尔值YES或NO。例如，以下代码片段验证文件是否可写：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr isWritableFileAtPath: @"/tmp/myfiles.txt"] == YES)
    NSLog (@"The File is writable");
else
    NSLog (@"The File is read only");
```

## 文件移动/重命名

moveItemAtURL函数用于重命名文件（前提是拥有适当权限）。该函数返回布尔值YES或NO，并接受要重定位的文件的路径名、目标路径以及一个可选的NSError对象（包含操作过程中发现的任何问题的信息）作为输入。如果不需要错误描述信息，此选项设置为NULL。如果目标文件路径已存在，此过程将失败。

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

NSURL *oldPath = [NSURL fileURLWithPath:@"/tmp/myfiles.txt"];
NSURL *newPath = [NSURL fileURLWithPath:@"/tmp/newfiles.txt"];

[filemgr moveItemAtURL: oldPath toURL: newPath error: nil];
```

## 复制文件

copyItemAtPath函数用于复制文件。与移动方法类似，此函数将源路径名、目标路径名和一个可选的NSError对象作为参数。返回的布尔结果指示操作是否成功：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr copyItemAtPath: @"/tmp/myfile.txt"
toPath: @"/Users/demo/newfiles.txt" error: NULL] == YES)
    NSLog (@"Copy-successful");
else
    NSLog (@"Copy-failed");
```

## 删除文件

removeItemAtPath函数从文件系统中删除由路径提供的文件。要删除的文件的路径名以及一个可选的NSError对象作为参数传递给该过程。操作的成功与否通常以布尔值YES或NO的返回值形式报告：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr removeItemAtPath: @"/tmp/myfiles.txt"
error: NULL] == YES)
    NSLog (@"Remove-successful");
else
    NSLog (@"Remove-failed");
```

## 创建符号链接

createSymbolicLinkAtPath函数用于创建指向特定文件的符号链接。该函数接受符号链接的路径、链接应指向的文件的路径以及一个可选的NSError对象。例如，以下代码从/tmp/Users/demo/myfiles21.txt生成指向预先存在的文件/tmp/myfiles.txt的符号链接：

```
NSFileManager *filemgr;

filemgr = [NSFileManager defaultManager];

if ([filemgr createSymbolicLinkAtPath: @"/tmp/myfiles2.txt"
withDestinationPath: @"/tmp/myfiles.txt" error: NULL] == YES)
    NSLog (@"Link-successful");
else
    NSLog (@"Link-failed");

NSFileManager *filemgr;
filemgr = [NSFileManager defaultManager];
if ([filemgr createSymbolicLinkAtPath: @"/Users/demo/files1.txt"
withDestinationPath: @"/tmp/myfiles.txt" error: NULL] == YES)
    NSLog (@"Remove-successful");
else
    NSLog (@"Remove-failed");
```

## 使用NSFileManager读取和写入文件

NSFileManager类提供基本的文件读写功能。与NSFileHandle类提供的可能性相比，这些功能相当有限，但仍然可能有所帮助。

首先，可以使用contentsAtPath方法读取文件的内容并将其存储在NSData对象中：

```
NSFileManager *filemgr;
NSData *databuffer;
filemgr = [NSFileManager defaultManager];
databuffer = [filemgr contentsAtPath: @"/tmp/myfiles.txt"];
```

将文件内容存储在NSData对象后，可以使用createFileAtPath方法将数据写入新文件：

```
databuffer = [filemgr contentsAtPath: @"/tmp/myfiles.txt"];
[filemgr createFileAtPath: @"/tmp/newfiles.txt"
contents: databuffer attributes: nil];
```

<google>IOSBOX</google> 在前面的示例中，我们将现有文件的内容转移到了新文件。但是，我们无法控制读取或写入的数据量，也无法将数据添加到现有文件的末尾。如果在前面的示例中文件/tmp/newfiles.txt之前已存在，它及其包含的任何数据都将被源文件的内容替换。需要一个更灵活的系统。Foundation框架以NSFileHandle类的形式提供了此功能。

## 使用NSFileHandle类管理文件

NSFileHandle类拥有多种方法，旨在提供与文件交互的更复杂机制。该类用于管理设备、网络套接字和文件。在以下部分中，我们将探讨此类的一些最常见应用。

## 创建NSFileHandle类型的对象

当以读取、写入或修改方式打开文件时，会生成一个NSFileHandle对象（用于读取和写入）。fileHandleForReadingAtPath、fileHandleForWritingAtPath和fileHandleForUpdatingAtPath函数用于此目的。打开文件后，在使用完毕后必须使用closeFile方法将其关闭。如果打开文件失败（例如尝试打开不存在的文件进行读取），这些方法将返回nil。

例如，以下代码示例以读写方式打开文件，然后在不实际修改文件的情况下将其关闭：

```
NSFileHandle *file;

file = [NSFileHandle fileHandleForWritingAtPath: @"/tmp/myfiles.txt"];

if (file == nil)
    NSLog(@"Failed to open the file");

[file closeFile];
```

## NSFileHandle文件偏移量和查找

NSFileHandle对象会跟踪文件中的当前位置。这称为文件偏移量。首次打开文件时，其偏移量为0（文件开头）。这意味着使用NSFileHandle方法的所有读取或写入操作都将从文件中的偏移量0开始。要在文件中的不同位置执行操作（例如在末尾追加数据），首先查找所需的偏移量是至关重要的。使用seekToEndOfFile函数将当前偏移量移动到文件末尾。例如，seekToFileOffset使我们能够定义偏移量应定位的文件内的特定位置。识别当前偏移量的最后一种方法是offsetInFile方法。偏移量保存为unsigned long，以容纳大文件大小。

以下示例以读取方式打开文件，然后使用一系列方法将偏移量移动到各个位置，并在每次更改后打印当前偏移量：

```
NSFileHandle *file;

file = [NSFileHandle fileHandleForUpdatingAtPath:
@"/tmp/myfiles.txt"];

if (file == nil)
    NSLog(@"Failed to open the file");

NSLog (@"Offset = %llu", [file offsetInFile]);

[file seekToEndOfFile];

NSLog (@"Offset = %llu", [file offsetInFile]);

[file seekToFileOffset: 30];

NSLog (@"Offset = %llu", [file offsetInFile]);

[file closeFile];
```

文件偏移量是使用NSFileHandle类处理文件的重要组成部分，因此请花时间确保我们理解这一概念。如果不知道当前偏移量，就很难预测数据将在文件中的哪个位置被读取或写入。

## 从文件读取数据

打开文件并为其分配文件句柄后，将从当前偏移量点读取该文件的内容。readDataOfLength函数从文件中读取指定数量的字节，从当前

offset。例如，下面的代码从文件中的偏移量 10 处读取 5 个字节。读取的数据以 NSData 对象的形式返回：

```
NSFileHandle *file;
NSData *databuffer;
file = [NSFileHandle fileHandleForReadingAtPath:
 @"/tmp/myfiles.txt"];
if (file == nil)
    NSLog(@"Failed to open the file");
[file seekToFileOffset: 10];
databuffer = [file readDataOfLength: 5];
[file closeFile];
```

## 将数据保存到文件

writeData 方法将 NSData 对象中的数据写入文件，从偏移量处开始。在 Objective-C 中，需要注意的是，这并不是插入数据，而是替换文件中相关位置的任何现有数据。

要查看此操作，我们必须先创建一个文件。在 /tmp 目录中创建一个名为 quickfox.txt 的文件，输入以下内容并保存它：

敏捷的棕色狐狸超过了迟缓的猎犬。

接下来，我们将开发一个程序，打开文件进行更新，导航到位置 10，然后在那里添加一些数据：

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
    @autoreleasepool {
    NSFileHandle *file;
    NSMutableData *data;
    const char *bytestring = "black dog";
    data = [NSMutableData dataWithBytes:bytestring
    length:strlen(bytestring)];
    file = [NSFileHandle
    fileHandleForUpdatingAtPath: @"/tmp/quickfox.txt"];

    if (file == nil)
        NSLog(@"Failed to open the file");

    [file seekToFileOffset: 10];

    [file writeData: data];

    [file closeFile];

    }
    return 0;
}
```

## 文件截断

truncateFileAtOffset 方法在提供的偏移量处截断文件。调用此函数时，将偏移量设为 0 以删除文件的全部内容：

```
NSFileHandle *file;

file = [NSFileHandle
fileHandleForUpdatingAtPath: @"/tmp/quickfox.txt"];

if (file == nil)
    NSLog(@"Failed to open the file");

[file truncateFileAtOffset: 0];

[file closeFile];
```

# 如何成为 iOS 开发者

iOS 开发者是创建移动应用程序的技术专业人员。他们利用在 iOS 操作系统和计算机编程语言方面的专业知识，制作人们每天使用的 App。如果我们欣赏利用技术构建新事物，可能会考虑从事 iOS 开发者的职业。本文将探讨 iOS 开发者的一些典型工作任务及其平均薪酬，以及成为一名 iOS 开发者可能采取的措施。

## 什么是 iOS 开发者？

iOS 开发者是为移动操作系统构建软件的人。他们使用计算机语言创建、测试和优化用户可以轻松下载和使用的程序。iOS 开发者可以作为软件公司中其他软件工程师和 IT 专家团队的一部分工作，也可以作为自由职业者。

## iOS 开发者做什么？

iOS 开发者的主要目标是设计让用户感到愉悦的移动 App。虽然 iOS 开发者的日常职责可能有所不同，但他们通常负责完成特定任务。在这个职位中，你可能会预期承担的职责包括以下内容：

- 测试、优化和调试程序以保证质量
- 识别潜在问题并克服挑战
- 编码和设计应用程序架构
- 发布程序供客户下载
- 持续进行维护以提升应用程序性能
- 开发并实施应用程序的修改
- 与团队其他成员合作设计和创建新功能

## iOS 开发者收入与就业前景

iOS 开发者的平均年收入为 115,556 美元。这可能取决于我们的学历、工作经验和技能组合。我们所在的行业、所就职公司的规模以及所在地区的生活成本都可能影响我们的薪水。除了年收入外，许多 iOS 开发者还能获得雇主提供的福利。最常见的福利包括：

- 健康保险
- 健康储蓄账户
- 远程工作机会
- 股票期权
- 带薪休假
- 通勤援助

美国劳工统计局（BLS）预计，软件开发人员、质量保证分析师和测试人员的就业将从 2019 年到 2029 年增长 22%，远高于所有职业的平均增长率。根据 BLS 的说法，这种增长可能归因于对计算机软件日益增长的需求。

## 如何成为 iPhone 程序员

以下是我们可以采取的一些措施，以开始我们的 iOS 开发职业生涯：

- 1. 攻读本科学位：虽然没有学士学位也有可能成为 iOS 开发者，但完成软件工程、计算机科学或数学专业的本科课程将帮助我们获得在该领域取得成功所需的知识和能力。此外，许多企业更倾向于选择在相关专业接受过正式培训的人才。在本科教育期间，我们可以学习以下课程，为成为 iOS 开发者做好准备：
  - 移动开发
  - 微控制器架构
  - 数据结构与算法
  - Web 开发
  - 网络
  - 操作系统导论
  - 嵌入式系统
  - 计算机编程语言
  - 汇编语言

- 2. 学习 Swift 和 Objective-C 课程：作为 iOS 开发者，你必须扎实掌握 Swift、SwiftUI 和 Objective-C。Swift 是一种基础编程语言，能够实现变量的创建

和函数的编写，以便在 SwiftUI（一个流行的 iOS 框架）中开发专业 App。这些包为我们提供了开发用户友好型 App 所需的所有资源。Objective-C 课程也可供学生了解另一种流行的 iOS 编程语言。

Swift 和 Objective-C 使用相同的 iOS 基础，但这两种语言略有不同。许多 iOS 开发者选择先学习 Swift，因为它更简单、更流行，但探索 Objective-C 可能会让你成为一名更全面的求职者。首先，搜索在线 Swift 和 Objective-C 课程。

- 3. 开发我们的软件：创建我们自己的 App 是作为 iOS 开发者取得进步的最有效方法之一。这将使我们能够尝试各种方法，并获得使用各种编程语言的实践经验。提供我们开发过的 App 示例可能有助于给招聘经理留下深刻印象，并展示我们的专业水平。

在我们的计算机上安装 Xcode，以应用你的 Swift、Objective-C 和其他编程语言专业知识。Xcode 是 iOS 应用程序开发者使用的集成开发环境（IDE）。该工具允许你编写代码、设计用户界面，并将我们的 App 发布给用户。

# 网络中的连接、数据与云

在当今移动设备无处不在且网络连接持续不断的时代，网络是一个基本问题。仅在 iOS 上，许多 App 都以一种或另一种方式使用网络，要么利用 iCloud 同步或 GameKit 通信架构等内置机制，要么直接与基于互联网的服务器通信。此外，客户期望往往与 EDGE、3G 和 HSPA+ 等广域移动网络的功能和限制相冲突，因此，作为应用程序开发者，你需要优化高延迟、低吞吐量的网络通道。

幸运的是，我拥有丰富的知识和专业知识，可以为这一主题做出贡献。本节介绍了 URL 加载机制以及异步、同步和半同步网络访问。我们将学习处理通过网络传输的各种形式数据的最佳实践，以及如何有效处理与系统无关的二进制数据。我们还将学习如何在网络上识别服务，建立自己的服务，并以同样的方式使其信息可访问。

也许最重要的是，我们将发现 Mac 和 iOS 上以下以网络为中心的编程基础背后的原理：

- 主线程绝不应访问网络。
- 尽可能使用异步网络原语。
- 对所有数据处理使用流。
- 确保数据处理和传输处理互不感知。

## 基本原则

虽然 Mac 和 iOS 上的数据访问 API 通常与存储无关，但从磁盘加载文件和通过网络读取文件之间可能存在显著差异。为了加强本节的教导，我们将花几分钟时间澄清这些区别，并为我们未来可能学到的任何网络知识提供坚实的基础。

无论是网络访问还是本地文件访问，多种问题都可能影响我们程序的性能。这些问题分为两大类：

在 Objective-C 中，延迟是指到达所需资源所需的时间长度。在讨论本地驱动器时，这通常指底层存储介质的寻道时间。这指的是网络命令数据包的往返时间。

吞吐量是指数据发送到或从资源检索的速度。通常，本地驱动器具有快速的吞吐量，每秒可传输数百兆字节。在网络上，这可能从每秒几十千兆字节到每秒几千字节不等。

带宽可用性也与这两类相关。对于本地存储，读写操作通常通过硬件总线进行，其吞吐量远大于硬盘。因此，除非同时使用许多磁盘，否则总吞吐量可能等于特定进程所使用的物理介质的吞吐量。这表明，如果我们同时读取或写入多个设备，那么与单独处理每个设备相比，每个设备的吞吐量可能不会显著增加。




然而，在网络上，可用带宽通常远远有限，单个活动可能会迅速耗尽所有可用带宽，使连接饱和。因此，并行运行多个进程可能会导致所有活动变慢，因为可用带宽在它们之间被分割。此外，在您的设备和实际资源之间还有其他节点，例如无线接入点和路由器。它们中的任何一个都可能存在带宽问题和大量其他客户端，并且可能会施加特定限制，以防止任何单个客户端使用过多带宽。例如，许多流行的接入点和路由器只允许来自单个客户端到单个目标资源的四个并发 HTTP 请求；其他所有请求都会被拒绝，直到前四个中的一些完成。因此，HTTP 客户端软件在内部应用相同限制通常是有益的，以防止多个并发活动空转并使用内存、CPU 和电池寿命等本地资源。

相比之下，通过网络从同一位置请求多个资源时，通常差异很小，尽管对同一本地磁盘上的文件这样做可能会导致显著变慢。寻道时间是基于磁盘的存储系统中延迟的根源。读取单个大文件时，磁盘会搜索一次文件，然后读取（大部分）连续的数据流。当多个文件被并发读写时，磁盘读写头必须在磁盘上反复来回移动以在文件之间切换，导致磁盘抖动。在计算机高强度活动期间，可以听到这些咔嗒声和咔哒声。固态存储的最新进步导致固态硬盘（SSD）广泛取代基于磁盘的磁性硬盘；因此，在这样的存储系统中，延迟问题远不那么令人担忧。iPhone 采用固态存储。

## 网络延迟

网络传输中延迟最常见的原因是网络拥塞（可能发生在路径上的任何点）或底层传输协议的低效率。有线和无线网络连接都使用以太网协议的变体。该协议负责识别本地网络上的其他设备，并高效地在它们之间传输数据。但是，使用蜂窝网络的移动设备使用 GSM 或 HSDPA 等协议，这些协议必须在设备在基站等端点之间快速移动时保持数据吞吐量。因此，与以太网相比，这些协议有大量开销。由于大多数以太网或 Wi-Fi 设备的吞吐量为每秒几十或几百兆比特，而 HSDPA+ 和“4G”蜂窝网络才刚刚开始超过 15 Mbit 阈值，这种情况更加严重。因此，通过蜂窝网络建立连接时通常会延迟整整一秒（甚至两秒），尤其是使用 GSM 和 3G 等较慢协议时。

如果您的应用程序建立许多连接，例如使用 HTTP 协议从服务器检索数据时，延迟可能是一个重大问题。想象一下，您需要进行大约 20 次不同的调用才能获取完整的 200 条评论列表（服务器每页返回 10 条）。默认情况下，每次调用都会建立一个新连接，每个连接都会有显著延迟。如果延迟很高，无论实际吞吐量速度如何，这将需要 10 到 40 秒，这不是一种愉快的体验。如果吞吐量同样缓慢，情况会更糟。我见过同步此类 API 数据的实现，当需要执行许多调用时，耗时超过一小时，网络延迟占用了其中一半以上的时间。

## 异步性

鉴于有如此多潜在问题在等待，我们必须以完全同步的方式与网络资源交互。我们再怎么强调这一点都不为过：无论在什么情况下，它都必须始终是异步的。

在 Objective-C 中，很容易让自己相信某事不需要异步执行。也许我们很少使用网络；也许我们只传输或接收少量数据。也许我们只是传输数据而不等待响应，或者我们只在响应用户交互时进行网络活动。我们听过所有这些理由，但我们有一些坏消息：网络最终还是会追上我们。例如：

- 我们很少使用网络：如果我们很少使用，用户可能不会预料到。与经常发生的情况相比，如果我们不常进行的操作导致程序无响应，用户更可能感到沮丧，因为他们无法预料它何时会发生。

- 我们只传输小数据包：小数据包在容量有限的网络上可能传输得相对较快，但网络延迟不考虑数据包大小。建立连接可能需要很长时间，以至于程序即使短时间内也会无响应，这是一件糟糕的事情。

- 我们只是发送消息；我们从不等待响应：即使我们不期待响应，我们的发送操作也不会完成，直到网络堆栈确认数据已成功接收。我们可能会使用数据传输无保证的协议，但对于传递用户数据，这是一个糟糕的选择；我们需要确保数据安全到达。

- 它总是由人为输入触发。因此用户已经学会预期稍微等待一下：用户可能会改变主意。如果一切都以同步方式执行，当用户认为操作耗时过长时，就无法异步中止该操作。

## 套接字、端口、流和数据报

OS X 和 iOS 网络系统使用 BSD 套接字技术。这使得网络连接类似于文件：数据通过写入或读取普通文件句柄来发送和接收，内核处理其余部分。还有其他功能，但出于我们的目的，我们不太可能需要检查它们。在处理网络连接时，主要区别在于数据和可写空间都无法按需访问。传入数据在通过传输介质到达之前不可访问，传出数据会暂时保存在系统缓冲区中，直到系统可以通过线路传输它。我们研究了 NSStream，并观察了基于这些概念的事件和方法：可读取的数据和可写入的空间。

网络连接的文件句柄称为套接字。一旦构建，它们可以像常规文件句柄一样使用，直到一个 NSFileHandle 对象包装它们。主要区别是无法在数据流中搜索；它纯粹是一个有序访问系统。

套接字有两种基本类型。

流套接字旨在在连接的两端之间传输大量有序数据。通常，底层传输保证按正确顺序交付数据。

另一方面，数据报套接字不提供任何交付或顺序保证。每个数据报被视为独立实体，不采取任何措施来保证所有数据报在网络上遵循相同路径。取决于每个节点的情况和行程，每个数据报可能采取不同路径。

数据报套接字通常使用互联网协议（IP）上的统一数据报协议（UDP），通常用于流媒体。底层数据流中特定位置的数据报预计会在特定时间到达。但是，数据在不按顺序接收每个字节的情况下被重新组装。如果我们曾经看过直播网络广播，很可能见过演讲者的图像被早期帧的碎片替代，看起来扭曲并缠绕以跟随演讲者的动作。这表明数据报缺失。偶尔，视频数据提供完整帧，而在中间，数据仅包含应用于前一帧以形成当前帧的更改。当完整帧缺失时，错误帧的图像会被扭曲以构建新帧，从而产生上述美学效果。

流套接字和 IP 上的传输控制协议（TCP）用于大多数网络通信。TCP 以牺牲到达时间保证为代价来保证交付。如果传输过程中出现问题，接收端点可以验证它是否正确接收了数据包，并在必要时请求重发。

TCP 协议还保证即使某些数据包正确到达而其他数据包未到达，顺序也会被保留；如果数据包 A 失败而数据包 B 成功，数据包 B 的内容将被保留，直到数据包 A 的内容成功交付。

TCP 还提供传输窗口。这些窗口允许每个端点向另一端传输其能有效处理的数据量。因此，与 UDP（统一数据报协议）不同，端点永远不会传输接收者当前无法处理的数据。另一方面，数据报协议旨在尽可能快地发送数据（或至少以恒定速度），使接收者可以简单地忽略在它能处理之前到达的任何数据包。

在以下情况下，我们将使用 TCP/IP 而不是数据报。数据报协议通常需要额外的应用程序级工作来有效处理丢失数据包等故障，这超出了本书的范围。

互联网协议位于 TCP 和 UDP 协议之下。这是我们可能已经认识的许多事物的起源：带点分十进制的 IP 地址，例如 192.168.23.5，源自 IP 协议版本 4。每个连接端点通过 IP 地址上的端口来访问，端口是一个 16 位整数，用于标识特定端点。有各种标准



向相关机构登记的端口分配，因此某些服务通常可通过知名端口号访问。例如，HTTP 使用端口 80，而 HTTPS 使用端口 443。在 TCP/IP 上提供时，Apple Filing Protocol 使用端口 548，还有许多其他常见分配在使用中，占据了协议 65535 个可用端口的很大一部分。

IPv4 使用的 32 位寻址机制仅允许大约 43 亿个不同的地址。再加上这些地址的大部分区域被限制仅用作本地网络私有地址或用于其他通信（例如多播 IP），因此我们地址耗尽并不意外。2012 年初，服务提供商获取了最后可用的 IPv4 地址。解决方案是当前实现的 IPv6，即最新的标准版本。此升级采用 128 位寻址方法，预计将远远超出当今所有人的生命周期。从软件角度来看，唯一的区别是地址的给定方式。

## Authentication

使用两种技术，URL 连接会将身份验证挑战告知其代理。首先，它将通过调用 –connection:shouldUseCredentialStorage 来确定是否使用内置凭据存储自动查找登录信息。当连接启动时，shouldUseCredentialStorage 为 true。如果代理未实现此方法，连接将假设响应为 YES。

如果从远程服务接收到身份验证挑战，将使用此值生成默认挑战响应。如果访问了凭据存储，此响应可能已包含有效凭据。如果实现了，代理的 –connection:willSendRequestForAuthenticationChallenge: 方法将提供有关挑战以及系统将尝试用来满足挑战的任何相关存储凭据的数据。这是将凭据添加到存储中以供后续使用的最常见技术。因此，我们通常应该实现它。

第二个参数是 NSURLAuthenticationChallenge 的实例，其中包含有关挑战的所有已知信息。我们可以使用此对象识别身份验证机制、建议的凭据（如果从存储中可访问或协议支持常见的“匿名”凭据）、先前失败尝试的次数等。

例如，我们可以访问一个 NSURLProtectionSpace 对象，它描述了应用凭据的域；这通常指所使用的主机、端口和协议，并且（取决于协议）还可以指定一个域（realm）以进一步限制身份验证的应用范围。例如，常规 HTTP 连接将提供 HTTP 协议、www.apple.com 主机和端口 80（HTTP 服务的默认端口）。

HTTP 的一个域示例可能是一个子文件夹：大概，主机的大部分内容可用，但访问 www.testsite.com/secure/ 需要凭据。在这种情况下，域将是“secure”，因为凭据仅提供对文件夹资源内对象的访问。保护空间还提供诸如安全连接的证书信任链以及凭据是否将安全传输等信息。我们可以使用其中任何一项来决定是否向服务器返回有效凭据。

问题的关键是生成 NSURLCredential 对象。要对服务进行身份验证，我们必须生成一个凭据并将其呈现给身份验证挑战的发送者，可通过 -sender 方法获取。身份验证挑战发送者是任何符合 NSAuthenticationChallengeSender 协议的对象，该协议定义了方法。

## Difference between Objective-C and Other Languages

### C AND OBJECTIVE-C

| C 语言 | Objective-C |
| --- | --- |
| 它是一种基于过程的语言。问题按顺序解决。 | Objective-C 是一种面向对象的计算机语言。它提供语法和语义以实现面向对象编程语言。但是，它不支持多重继承属性。 |
| C 语言可称为 Objective-C 的子集 | Objective-C 是 C 编程语言的超集。除了 C 编程语言外，它还具有类和对象。 |
| C 语言的指针容易受到安全威胁。它本质上是一种低级语言，与汇编语言过于相似。 | Objective-C 使用空指针，因此与 C 相比是类型安全的。Objective-C 是一种将 C 与 Smalltalk 消息风格相结合的高级编程语言。 |
| C 编程语言不提供类。Bjarne Stroustrup 创建了 C++ 编程语言，以将类等面向对象功能引入 C 编程语言。 | Objective-C 是一种支持类和动态运行时的面向对象编程语言。 |
| 它使用自顶向下的编程方法论。 | 它使用自底向上的编程方法论。 |
| 在这种编程语言中，大型程序代码被分解为称为函数的较小块。 | 在这种编程语言中，大型程序代码被分解为称为对象和类的较小代码。 |
| 它仅支持指针。 | 指针和引用均受支持。 |
| 程序开头必须声明变量。 | 变量可以在编程语言中的任何位置指定。 |
| C 编程语言不提供异常处理。 | Objective-C 中的异常处理可以使用 catch 和 try 块实现。 |
| C 禁止定义带有默认参数的函数。 | 它允许定义带有默认参数的函数。 |
| C 无法执行 Objective-C 代码。 | Objective-C 能够执行 C 代码。 |
| C 包括 malloc()、calloc() 和 free()，分别用于动态内存分配和释放。 | Objective-C 包括 new 和 delete 运算符，用于内存分配和释放。 |
| C 编程语言中不保护数据。 | Objective-C 使用封装概念实现安全性。 |
| 没有内联函数设施。 | 它支持内联函数。 |
| C 不允许函数和运算符重载。 | Objective-C 允许函数和运算符重载。 |
| 它通常被称为函数驱动语言。 | 它被称为面向对象编程。 |
| 不支持封装、数据隐藏、继承、多态性和抽象。 | Objective-C 最基本的特征是封装、数据隐藏、继承、多态性和抽象。 |
| C 语言不支持模板。 | Objective-C 兼容模板。 |
| 它有利于嵌入式服务。 | 它有助于游戏、网络等。 |

## C++ Language and Objective-C

| 序号 | C++ | Objective-C |
| --- | --- | --- |
| 01. | C++ 是一种高级、面向对象、过程式、通用编程语言。它曾被称为“带类的 C”。它是 C 编程语言的扩展。 | Objective-C 语言是一种通用的面向对象编程语言，为面向对象编程提供语法和语义，并作为 C 编程语言的超集运行。1980 年，Productivity Products International（PPI）的 Brad Cox 和 Tom Love 设计了该产品。 |
| 02. | Bjarne Stroustrup 于 1980 年在贝尔实验室创建了它。 | |
| 03. | 它允许多重继承。 | 它不兼容多重继承。 |
| 04. | 在 C++ 中，结构体和类的处理方式相同。 | 在 Objective-C 中，结构体和类的处理方式不同。 |
| 05. | 在 C++ 中，使用方法来调用已实现的功能。 | 在 Objective-C 中，使用消息传递来调用已实现的功能。 |
| 06. | 它是一种静态类型语言。 | 它是一种动态类型语言。 |
| 07. | 使用 true、false 和 bool。 | 它使用 YES、NO 和 BOOL。 |
| 08. | 存在标准模板库。 | 它缺乏模板库。 |
| 09. | 使用 C++ 的企业包括 Evernote、LinkedIn、Opera、Microsoft、NASA 和 Facebook。 | Uber、Pinterest、Instagram、Slack、Instacart 及更多企业使用 Objective-C。 |





![](img/71198cb7d44aaff73322e67f971b537e_324_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# Objective-C 速查表

## 假设

此速查表假设我们的项目已启用自动引用计数（ARC）。祝使用愉快

## 类头文件 (.h)

```
#import "HeaderFile.h"
@interface Class_Name : SuperClass {
// declare the instance variables
} // (optional)

// define-properties
// define-methods (including any
// custom-initializers) @end
```

## 类实现文件 (.m)

```
#import "ClassName.h" @implementation ClassName
// synthesize properties (optional in
// the Xcode 4.4+)
// implement-methods (including any
// custom-initializers, and dealloc) @end
```

## 定义方法

- - (anytype)doIt;
- - (anytype)doItWithX:(anytype)x;
- - (anytype)doItWithX:(anytype)x andY: (anytype)y;

## 实现方法

```
- (anytype)doItWithX:(anytype)x andY:(anytype)y {
    //Do something with x and y... return retVal;
}
```

## 创建类实例

```
ClassName * my_Class = [[ClassName alloc] init];
```

## 调用方法

```
[myClass doIt]; [myClass doItWithX:x];
[myClass doItWithX:x andY:y];
```

## 定义属性

```
@property (attribute1, attribute2) property_Name;
```

| strong | 为保持对象存活而添加引用 |
|---|---|
| weak | 对象可能消失，并变为 nil |
| assign | 普通赋值，无引用 |
| copy | 赋值时进行拷贝 |
| nonatomic | 非线程安全，提高性能 |
| readwrite | 创建 getter 和 setter（默认） |
| readonly | 仅创建 getter |

## 合成属性

```
//Optional in Xcode 4.4+ @synthesize property_Name;
@synthesize property_Name=
    _myInstanceVariable;
```

## 使用属性

```
[myClass setProperty_Name:x]; myClass.property_Name =
    x; // alternative
x = [myClass property_Name];
x = test.property_Name; // alternative
```

## 声明变量

```
anytype my_Variable;
```

| 类型 | 值 |
|---|---|
| Int | 1, 2, 500, 10000 |
| float | 1.5, 3.14, 578.234 |
| double | |
| BOOL | YES, NO, TRUE, FALSE |
| ClassName * | NSString *, NSArray *, 等等 |
| id | 可保存任何对象的引用 |

## 自定义初始化器示例

```
- (id)initWithParam:(anytype)param { if ((self = [super init])) { self.property_Name = param; } return self; }
```

## NSString 快速示例

```
NSString *personOne = @"Raj"; NSString *personTwo = @"Sham"; NSString *combinedString = [NSString stringWithFormat:@"%@: Heyyy, %@!", personOne, personTwo]; NSLog(@"%@ %@", combinedString); NSString *tipString = @"24.99"; float tipFloat = [tipString floatValue];
```

## NSArray 快速示例

```
NSMutableArray *array = [NSMutableArray arrayWithObjects: personOne, personTwo, nil]; [array addObject:@"Waldo"]; NSLog(@"%d items!", array.count); for (NSString *person in array) { NSLog(@"Person: %@", person); } //Xcode 4.4+ alt: array[2] NSString *waldo = [array objectAtIndex:2];
```

![](img/71198cb7d44aaff73322e67f971b537e_328_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 索引

- A
- 抽象语法树（AST），240–241
- iOS 中的加速度计，130–131
- 访问控制，211, 215–216
- 适配器设计模式，231
- 地址空间布局随机化（ASLR），248
- Objective-C 的优势，262
- AFNetworking，245
- 分配和初始化 Objective-C 对象，76
- 匿名分类，94
- AppDelegate，120
- AppDelegate.h，120
- AppDelegate.m，120–122
- Apple，1, 8, 102, 210, 250, 283
- iOS 中的应用程序调试，171
- 断点异常，172
- 断点，设置，171–172
- 选择，171
- 编码错误，定位，171
- Google APIs，172–174
- App Store，上传应用程序框架至，221
- ARC，参见 自动引用计数
- 参数，31
- 参数和返回值，块接受，35
- 算术转换，60–61
- Objective-C 中的算术运算符，23
- 数组名，39
- Objective-C 中的数组，38, 46, 116
- 访问数组元素，39–40
- 声明数组，38–39
- 深入，40
- 初始化，39
- arraySize 常量，39
- ASLR，参见 地址空间布局随机化
- 赋值运算符，25–26
- AST，参见 抽象语法树
- 异步性，297–298
- 攻击面，256–257
- iOS 中的音频和视频，146–148
- 身份验证，300–301
- iOS 中的自动布局，163
- 我们示例的目的，163
- 我们的策略，163–164
- 涉及的步骤，164–167
- 自动垃圾回收，282
- 自动引用计数（ARC），110–111, 225, 227, 265
- 在其中处理内存，170
- 有效过程，226
- AVAudioSessionCategoryPlayback，195
- B
- 基类和派生类，81–83
- 位字段，52
- 位运算符，24–25
- Objective-C 中的块，34, 190–191
- 块接受的参数和返回值，35
- 简单块的实现，35
- 简单块声明语法，35
- 块使用的类型定义，35–36
- BLS，参见 劳工统计局
- 断点异常，172
- 断点，设置，171–172
- Brightcove Player SDK 头文件，导入，198
- Brightcove SDK，198
- 在 Objective-C 中构建对象，73
- 创建包结构，217–218
- 劳工统计局（BLS），293
- C
- C++，264, 283
- Objective-C 与 C++ 的对比，3–4
- 被调用方法，32
- iOS 中的相机管理，132–134
- C 和 Objective-C，301–303
- 捕获异常，270–271
- Objective-C 中的分类，91–93, 281
- 字符常量，20
- Objective-C 的特性，75
- 类堆
- 类，205–307
- C 内部，283
- Clang 静态分析器，226
- 类，74, 93
- 层次结构，83–84
- 与对象，183–185
- 类簇，101
- 类方法，188
- 属性和访问器方法，188–190
- closeFile 方法，288
- Cocoa 开发者，228
- 代码管理，207
- iOS 中的设计模式，228
- 适配器设计模式，231
- 使用的优势，237
- 命令设计模式，233
- 组合设计模式，233
- 装饰器设计，230
- 外观设计模式，229–230
- 工厂方法设计，232
- 迭代器设计模式，233
- 中介者设计模式，233
- 备忘录模式，231
- 模型-视图-演示者（MVP），235–236
- MVC，234–235
- MVVM，236
- 观察者设计模式，231–232
- 准备使用设计模式开发 iOS 应用程序，238
- 单例设计模式，233–234
- 策略模式，232
- VIPER，237
- 利用动态框架，215
- 部署动态结构，210
- 访问控制，211
- 开发代码，211
- 设置项目，210–211
- 伞头文件，211
- 通用支持，212–215
- 框架解剖，209
- 动态框架，209–210
- 处理器、架构和切片，210
- 静态框架，209–210
- 框架，208–209
- Objective-C 中的内存管理，221
- 自动引用计数（ARC），225–226
- 使用分析工具调试内存问题，226
- 目标，226–228
- 手动保留-释放（MRR），222–224
- 静态框架，215
- 访问控制，215–216
- App Store，上传应用程序框架至，221
- 创建包结构，217–218
- 编译和构建框架，221
- 开发代码，215
- 修改构建设置以支持，216
- 模块支持，216–217
- 打包，216
- 建议，220
- 设置项目，215
- 伞头文件，216
- 通用支持，218–220
- 利用，220
- 代码优化，239
- 编译时间，239–240
- 控制结构，251–252
- 枚举，256
- extern, const, 和 static，255
- for，253
- 头文件前缀，254
- import，253
- 方法，250–251
- 命名，255–256
- 运算符，250
- 流水线，240–243
- pragma mark 和实现组织，251
- 私有方法和属性，254–255
- 属性，254
- 截图数据，恢复后台披露，245
- 安全，243
- 通过 HTTPS 资源缓存进行安全浏览，244–245
- SSL 固定，245–250
- switch，252–253
- 系统加固，256
- 优势，257
- 以减少“攻击面”，256–257
- 类型，250
- while，253
- 定位编码错误，171
- Objective-C 中的集合，106–107
- 命令设计模式，233
- 命令行参数，64–65
- 注释，11–12
- 组合设计模式，233
- Objective-C 中的组合对象，101
- 类簇，101
- 示例，102–104
- 条件运算符?，30
- 常量定义：，21
- const 关键字，22
- #define 预处理器，21–22
- Objective-C 中的常量，19
- Const 关键字，22
- contentsEqualAtPath 函数，284
- 循环的控制语句，28
- 控制结构，115
- copyItemAtPath 函数，286
- createSymbolicLinkAtPath 函数，286
- 自定义错误，278–280
- D
- 数据，操作和，67–68
- Objective-C 中的数据封装，88
- 示例，90–91
- 创建策略，91
- 数据报套接字，298
- 数据成员，访问，76
- 模块化，78–79
- 属性，77–78
- 可重用性，79–80
- 将数据保存到文件，290–291
- Objective-C 中的数据类型，13, 115
- 字符常量，20
- 常量定义，21
- const 关键字，22
- #define 预处理器，21–22
- Objective-C 中的常量，19
- 浮点类型，14–15
- 浮点字面量，19–20
- 整数字面量，19
- 整数类型，14
- 左值和右值，18
- 打印日志，115
- 字符串字面量，21
- 变量声明，17–18
- 变量定义，16–17
- Objective-C 中的变量，15–16
- void 类型，15
- Objective-C 中的决策，29
- 条件运算符?，30
- 已声明属性，189
- 声明数组，38–39
- 装饰器设计，230
- #define 与 typedef，58
- .defined() 运算符，56
- #define 预处理器，21–22
- Objective-C 类定义，75
- Objective-C 中的委托模式，267
- iOS 中的设计模式，228
- 适配器设计模式，231
- 使用的优势，237–238
- 命令设计模式，233
- 组合设计模式，233
- 装饰器设计，230





- 中介者设计模式, 233
- 备忘录模式, 231
- 模型-视图-演示器 (MVP), 235–236
- MVC, 234–235
- MVVM, 236
- 观察者设计模式, 231–232
- 使用准备开发 iOS 应用程序, 238
- 单例设计模式, 233–234
- 策略模式, 232
- VIPER, 237
- 错误检测, 276–278
- 开发，Objective-C 用于, 263–264
- 字典类, 117
- didFinishLaunchingWithOptions 函数, 198
- 双重间接, 21
- Objective-C 的缺点, 4
- 动态类型变量, 185
- Objective-C 中的动态绑定, 99–101
- 动态框架, 209–210
  - 利用, 215
- 动态运行时间, 282
- 动态结构开发, 210
  - 访问控制, 211
  - 开发代码, 211
  - 设置项目, 210–211
  - 伞形头文件, 211
  - 通用支持, 212–215
- 动态类型, 280
- 动态性, 3, 85

## E

- "编辑活动方案" 选项, 171
- iOS 上发送电子邮件, 144–146
- Objective-C 环境, 6
- Objective-C 中的错误处理, 62, 275
  - 自定义错误, 278–280
  - 错误检测, 276–278
  - 错误域, 276
  - NSError, 62–64
  - NSError 类, 275–276
- 错误、异常和, 268–269
- 异常, 269
  - 捕获, 270–271
  - 和错误, 268–269
  - 创建, 270
  - NSException 类, 269–270
  - 抛出, 271–274
- Objective-C 中的扩展, 94
  - 特征, 95
  - 示例, 95–96

## F

- 外观设计模式, 229–230
- iOS 上的 Facebook, 167–169
- 工厂方法设计, 232
- Objective-C 中的快速枚举, 106
  - Objective-C 中的集合, 106–107
- 水龙头对象, 72, 89
- Objective-C 语言特性
  - 访问 Apple 产品, 283
  - iOS 产品使用情况收集, 282
  - C++ 流畅, 283
  - 类别, 281
  - 内置 C, 283
  - 类, 280
  - 动态运行时间, 282
  - 动态类型, 280
  - 内省, 282
  - 消息发送, 281
  - 可选静态类型, 281
  - 简单性, 283
- FileHandleForReadingAtPath, 288
- FileHandleForUpdatingAtPath, 288
- FileHandleForWritingAtPath, 288
- iOS 中的文件处理, 148
  - iOS 中的自动布局, 163
    - 示例目的, 163
    - 涉及的步骤, 164–167
    - 策略, 163–164
  - iOS 中的 GameKit, 159–162
  - iOS 中的 iAd 集成, 158–159
  - iOS 中的应用内购买, 152–158
  - iOS 上的地图访问, 150–152
  - 方法, 148
    - 检查 Objective-C 中给定路径是否存在文件, 148
    - 检查它是否可写、可读和可执行, 149
    - 比较两个文件的内容, 148–149
    - 复制文件, 149
    - 移动文件, 149
    - 读取文件, 149
    - 删除文件, 149
    - 写入文件, 149
  - iOS 中的故事板, 162–163
  - iOS 上的 Twitter 和 Facebook, 167–169
- 文件截断, 291
- 第一个 iPhone 应用程序
  - iOS 中的加速度计, 130–131
  - iOS 中的动作和出口, 124–125
  - iOS 中的音频和视频, 146–148
  - iOS 中的相机管理, 132–134
  - 代码, 111
    - AppDelegate.h, 120
    - AppDelegate.m, 120–122
    - ViewController.h, 123
    - ViewController.m, 123–124
  - iOS 中的代理, 125
    - 创建, 126–128
  - iOS 中的位置处理, 134–137
  - iOS 上发送电子邮件, 144–146
  - iOS 上的 SQLite 数据库, 137–144
  - UI 元素, 128
    - 焦点, 128
    - 插入, 128
    - 列表, 129
    - 策略, 128
  - iOS 中的通用应用程序, 131–132
- 浮点数，类型, 14–15
- 浮点数字面量, 19–20
- Foundation 框架, 6, 101, 104, 269
  - 按功能划分的基础类, 105
- 框架结构, 209
  - 动态框架, 209–210
  - 处理器、架构和切片, 210
  - 静态框架, 209–210
- 框架, 208–209
- 按功能划分的基础类, 105
- 函数式编程, 177, 178, 180
  - 块, 190–191
  - 类和对象, 183–185
  - 类方法, 188
  - 属性和访问器方法, 188–190
  - 定义初始化方法, 200
    - 使用 Brightcove 库, 202
    - 配置播放器, 201–202
    - 查看代码, 203–205
    - 设置播放器, 200–201
  - 与语言设计, 181
  - 方法和通信, 185–187
  - ObjC 运行时, 180
  - 对象-函数式编程, 178
  - 协议和类别, 192
  - 类型和编码策略, 193–195
  - 创建视频应用, 195
    - 导入 Brightcove Player SDK 头文件, 198
    - 自定义项目, 198–199
    - 文档, 199–200
    - 查看代码, 198
    - 设置应用工作室行为, 195–198
    - 构建视图控制器类声明, 198
    - 视图控制器实现，构造函数, 198
  - 编写 Objective-C 代码, 181–183
- 函数参数, 34
- Objective-C 中的函数, 30, 69, 71
  - 被调用的方法, 32–34
  - 创建方法, 31–32
  - 方法声明, 32
  - 函数参数, 34

## G

- iOS 中的 GameKit, 159–162
- GCC，参见 GNU 编译器集合
- GCC 编译器, 7
- generateRandomInteger(), 274
- “Getter”访问器方法, 188
- GIDGoogleUser, 172
- GNU 编译器集合 (GCC), 259
- Objective-C 的目标, 74, 85
- Google API, 172–174

## H

- "Hello Everyone" Objective-C 示例, 9–11
- helpAnchor, 276
- iOS 中的 iAd 集成, 158–159
- 标识符, 12
- 实现和接口, 68–71
- iOS 中的应用内购买, 152–158
- 收入和就业预测, 292–293
- 无限循环, 28–29
- Objective-C 中的继承, 80
  - 访问控制和继承, 83
  - 类，层次结构, 83–84
  - 子类，定义, 84
  - 基类和派生类, 81–83
  - 动态性, 85
- 定义初始化方法, 200
  - 使用 Brightcove 库, 202
  - 配置播放器, 201–202
  - 查看代码, 203–205
  - 设置播放器, 200–201
- 初始化 ActiveView C 对象, 76
- 整数字面量, 19
- 整数提升, 59–60
- 整数，类型, 14
- 接口，实现和, 68–71
- 接口和 API, 113
  - iOS 中的应用程序调试, 171
  - 断点异常, 172
  - 设置断点, 171–172
  - 选择, 171
  - 定位编码错误, 171
  - Google API, 172–174
- iOS 中的文件处理, 148
  - iOS 上访问地图, 150–152
  - iOS 中的自动布局, 163–167
  - iOS 中的 GameKit, 159–162
  - iOS 中的 iAd 集成, 158–159
  - iOS 中的应用内购买, 152–158
  - 方法, 148–149
  - iOS 中的故事板, 162–163
  - iOS 上的 Twitter 和 Facebook, 167–169
- 第一个 iPhone 应用程序, 118
  - iOS 中的加速度计, 130–131
  - iOS 中的动作和出口, 124–125
  - AppDelegate.h, 120
  - AppDelegate.m, 120–122
  - iOS 中的音频和视频, 146–148
  - iOS 中的相机管理, 132–134
  - iOS 中的代理, 125–128
  - iOS 中的位置处理, 133–137
    - iOS 中发送电子邮件, 144–146
    - iOS 中的 SQLite 数据库, 137–144
  - UI 元素, 128
  - UI 元素列表, 129
  - iOS 中的通用应用程序, 131–132
  - ViewController.h, 123
  - ViewController.m, 123–124
- Objective-C 中的 iOS, 113
  - 数组, 116
  - 类别, 116–117
  - 类方法, 114–115
  - 控制结构, 115
  - 字典类, 117
  - 环境设置, 117–118
  - 实现和接口, 113–114
  - 导入 Objective-C 数据类型, 115
  - 实例方法, 115
  - 界面构建器, 118
  - 对象创建, 114
  - 属性, 116
  - iOS 模拟器, 118
  - Xcode 安装, 117–118
  - iOS 中的加速度计, 130–131
  - iOS 中的动作和出口, 124–125
  - iOS 中的应用程序调试, 171
  - 应用程序异常, 172
  - 断点设置, 171–172
  - 选择, 171
  - 定位编码错误, 171
  - Google API, 172–174
  - iOS 中的音频和视频, 146–148
  - iOS 中的自动布局, 163
    - 我们示例的目的, 163
    - 我们的策略, 163–164
    - 涉及的步骤, 164–167
  - iOS 中的相机管理, 132–134
  - 数据类型, 115
  - 打印日志, 115
  - iOS 中的代理, 125
    - 创建, 126–128
  - iOS 中的 GameKit, 159–162
  - iOS 中的 iAd 集成, 158–159
  - iOS 中的应用内购买, 152–158
  - iOS 中的位置处理, 134–137
  - iOS 上的地图访问, 150–152
  - iOS 中的内存管理, 170
    - 内存分配的分析方法, 171
    - 挑战, 170
    - 在 ARC 中处理内存, 170
    - 规则, 170
    - 工具, 170
  - 方法, 114
    - 类方法, 114–115
    - 实例方法, 115
    - 对象创建, 114
    - 属性, 116
    - 访问, 116
  - iOS 中发送电子邮件, 144–146
  - iOS 模拟器, 118
  - iOS 中的 SQLite 数据库, 137–144
  - iOS 中的故事板, 162–163
  - Twitter 和 Facebook, 167–169
  - iOS 中的通用应用程序, 131–132
- iOS 中的内存管理, 170
  - 内存分配的分析方法, 171
  - 挑战, 170
  - 在 arc 中处理内存, 170
  - 规则, 170
  - 工具, 170
- 界面构建器, 118
  - @interface 关键字, 75, 95
- 互联网协议 (IP), 299
- 内省, 282
- iOS 设计模式, 228
  - 适配器设计模式, 231
  - 采用的优势, 237–238
  - 命令设计模式, 233
  - 组合设计模式, 233
  - 装饰器设计, 230
  - 外观设计模式, 229–230
  - 工厂方法设计, 232
  - 迭代器设计模式, 233
  - 中介者设计模式, 233
  - 备忘录模式, 231
  - 模型-视图-演示器 (MVP), 235–236
  - MVC, 234–235
  - MVVM, 236
  - 观察者设计模式, 231–232
  - 使用准备开发 iOS 应用程序, 238
  - 单例设计模式, 233–234
  - 策略模式, 232
  - VIPER, 237
- iOS 开发者, 292
  - 收入和就业预测, 292–293
  - 担任, 291
- IP，参见互联网协议
- iPhone 应用程序
  - 应用程序，参见第一个 iPhone 应用程序
- iPhone 程序员, 293
  - 开发软件, 294
  - Swift 和 Objective-C 类, 293–294
  - 攻读本科学位, 293
- isEqual: 方法, 194
- 迭代器设计模式, 233
- 连接参数, 31
- 键值编码 (KVC), 188
- 键值观察 (KVO), 232
- 键, 12
- keySecAttrAccessible 属性, 243
- KVC，参见键值编码
- KVO，参见键值观察
- 语言特性, 264
  - 强引用和弱引用, 265–268





## L
- 学习Objective-C, 6
- 在2022年, 263
- 开发中使用的Objective-C, 263-264
- Swift, 264
- 线上应用中禁用日志, 61
- 本地环境配置, 6
- localizedDescription, 275
- localizedFailureReason, 275
- localizedRecoveryOptions, 275
- iOS中的位置处理, 134-137
- Objective-C中的日志处理, 61
- 线上应用中禁用日志, 61
- NSLog方法, 61
- Objective-C中的逻辑运算符, 24
- Objective-C中的循环, 27
- 控制语句, 28
- 无限循环, 28-29
- 左值, 18

## M
- Mac OS安装, 8
- 宏延续, 55
- makeKeyAndVisible函数, 122
- MallocCorruptionAbort, 249
- 手动保留-释放(MRR), 108, 222
- 基本MRR规则, 109-110
- 基本MRR规则, 223-224
- MapKit框架, 150
- iOS上的地图访问, 150-152
- Max()函数, 34
- 中介者设计模式, 233
- 备忘录模式, 231
- iOS中的内存管理, 170
- 内存分配的分析方法, 171
- 挑战, 170
- ARC中的内存处理, 170
- 规则, 170
- 工具, 170
- Objective-C中的内存管理, 107, 221
- 自动引用计数(ARC), 110-111, 225-226
- 使用分析工具调试内存问题, 226
- 目标, 226
- 原子和非原子, 228
- 避免崩溃, 227
- 强引用与弱引用, 227
- 手动保留-释放(MRR), 108-110, 222-224
- 消息发送, 281
- 消息传递的隐喻, 73-74
- 消息传递的隐喻, 73-74
- 方法
- 被调用的方法, 32-34
- 创建, 31-32
- 声明, 32
- 方法体, 31
- 方法名, 31
- 方法安全测试指南, 249
- 移动视图呈现者(MVP), 235-236
- Objective-C中的模块, 78-79
- Objective-C中的模块, 216-217
- moved属性, 216-217
- MRR，参见手动保留-释放
- MVC, 234-235
- MVP，参见模型-视图-呈现者
- MVVM, 236
- myAppObject, 187
- MyClass, 97
- MyProtocol, 97

## N
- Objective-C的缺点, 262-263
- 网络, 294
- 异步性, 297-298
- 身份验证, 300-301
- 基本原则, 295-296
- 网络延迟, 296-297
- 套接字、端口、流和数据报, 298-300
- NSArray类, 102
- NSError, 62-64
- NSError类, 275-276
- NSError对象, 62
- NSException类, 269-270
- NSFileHandle，创建其对象, 288
- NSFileHandle类，利用其管理文件, 288
- NSFileHandle文件偏移量和查找, 288-289
- NSFileManager类, 284
- 获取NSFileManager引用, 283
- Objective-C中的检查, 284-285
- 检查文件是否存在, 284
- 两个文件内容的比较, 284
- 删除文件, 286
- 文件移动/重命名, 285
- 创建文件副本, 286
- NSFileHandle，创建其对象, 288
- NSFileHandle类，利用其管理文件, 288
- NSFileHandle文件偏移量和查找, 288-289
- 使用NSFileManager读写文件, 287-288
- 创建符号链接, 286-287
- NSLog方法, 41, 115
- NSMutableString类, 191
- NSNotificationCenter类, 191
- NSString, 36-37, 101
- NSString, 44
- NULL指针, 43
- 井号运算符, 55
- Objective-C中的数字, 36-38

## O
- OAuth 2.0流程, 172
- ObjC运行时, 180
- Objective-C预处理器(OCPP), 52, 53-54
- 对象内存管理, 107
- 对象模型, 71-73
- 面向对象编程(OOP), 67
- 分配和初始化Objective-C对象, 76
- Objective-C中的分类, 91
- 分类特征, 92-93
- Objective-C的特征, 75
- Objective-C中的组合对象, 101
- 类簇, 101
- 示例, 102-104
- Objective-C中的数据封装, 88
- 示例, 90-91
- 创建策略, 91
- 访问数据成员, 76
- 模块化, 78-79
- 属性, 77-78
- 可重用性, 79-80
- Objective-C类定义, 75
- Objective-C中的动态绑定, 99-101
- Objective-C中的扩展, 94
- 特征, 95
- 示例, 95-96
- Objective-C中的快速枚举, 106
- Objective-C中的集合, 106-107
- Objective-C中的Foundation框架, 104
- 基于功能的基础类, 105
- 实现和接口, 68-71
- Objective-C中的继承, 80
- 访问控制和继承, 83-84
- 基类和派生类, 81-83
- 类层次结构, 83-84
- 动态性, 85
- 子类定义, 84
- Objective-C中的内存管理, 107
- 自动引用计数(ARC), 110-111
- 手动保留-释放(MRR), 108-110
- 消息传递的隐喻, 73-74
- 对象模型, 71-73
- 操作和数据, 67-68
- Objective-C中的多态性, 85-88
- Objective-C中的冒充, 93
- 限制, 93-94
- Objective-C中的协议, 96-99
- 观察者设计模式, 231-232
- OCPP，参见Objective-C预处理器
- OOP，参见面向对象编程
- OpenStep, 259
- 运算符和数据, 67-68
- Objective-C中的运算符, 22
- 算术运算符, 23
- 赋值运算符, 25-26
- 位运算符, 24-25
- 逻辑运算符, 24
- Objective-C中运算符优先级, 26-27
- 关系运算符, 23
- sizeof和三元运算符, 26
- Objective-C中运算符优先级, 26-27
- 可选静态类型, 281

## P
- 参数化宏, 56-57
- Objective-C中的指针, 41
- 详情, 43-44
- NULL指针, 43
- 指针的工作原理, 42
- 多态性, 85-88, 99
- poseAsClass方法, 93
- Objective-C中的冒充, 93
- 限制, 93-94
- #pragma mark和实现组织, 251
- 预定义宏, 54-55
- Objective-C中的预处理器, 52
- 示例, 53-54
- 运算符, 55
- defined()运算符, 56
- 宏延续, 55
- 字符串化, 55
- 令牌粘贴运算符, 55-56
- 参数化宏, 56-57
- 预定义宏, 54-55
- 打印日志, 115
- processCompleted, 96, 99
- 处理器、架构和切片, 210
- Objective-C中的属性, 77-78
- 协议和分类, 192
- 类型和编码策略, 193-195
- Objective-C中的协议, 96-99

## R
- readDataOfLength函数, 289
- 从文件读取数据, 289-290
- 选择Objective-C的原因, 2-3
- recoverySuggestion, 275
- 关系运算符, 23
- removeItemAtPath函数, 286
- resolveClassMethod, 180
- resolveInstanceMethod, 180
- 恢复后台截图数据披露, 245
- 返回类型, 31
- Objective-C中的可重用性, 79-80
- 右值, 18

## S
- 截图数据，恢复后台披露, 245
- SecRandomCopyBytes, 247
- 安全代码, 243
- 通过HTTPS响应缓存实现安全, 244-245
- seekToEndOfFile函数, 289
- 分号, 11
- 在iOS上发送电子邮件, 144-146
- setPropertyName:, 188
- 设置Objective-C环境, 6
- 首选编辑器, 6-7
- GCC工具, 7
- 本地环境配置, 6
- Mac OS安装, 8
- Unix/Linux安装, 7-8
- Windows安装, 9
- 简单块的实现, 35
- 简单块声明语法, 35
- 简单性, 283
- iOS模拟器, 118
- 一维数组, 39
- 单例设计模式, 233-234
- sizeof和三元运算符, 26
- Smalltalk, 260
- 固态硬盘(SSD), 296
- iOS中的SQLite数据库, 137-144
- SSD，参见固态硬盘
- SSL证书锁定, 245-250
- 静态框架, 209-210, 215
- 访问控制, 215-216
- 将应用程序框架上传至App Store, 221
- 创建包结构, 217-218
- 编译和构建框架, 221
- 开发代码, 215
- 修改构建设置以支持, 216
- 模块支持, 216-217
- 打包, 216
- 建议, 220
- 设置项目, 215
- 伞头文件, 216
- 通用支持, 218-220
- 利用, 220
- iOS中的故事板, 162-163
- 创建策略, 91
- 策略模式, 232
- 流套接字, 299
- 字符串化, 55
- 字符串字面量, 21
- Objective-C中的字符串, 44-46
- Objective-C程序结构, 9-11, 46
- 访问结构成员, 47-48
- 位字段, 32
- 创建, 47
- 作为函数参数, 48-50
- 指向结构的指针, 50-51
- 下标表示法, 84
- 超类, 80
- Swift, 260, 264
- Objective-C与Swift, 3, 261, 293-294
- Swift 5, 263
- Objective-C中的语法
- 注释, 11-12
- 标识符, 12
- 关键字, 12
- 分号, 11
- 标记, 11
- 空白符, 12-13
- 系统加固, 256
- 优势, 257
- 以减少“攻击面”, 256-257

## T
- TCP，参见传输控制协议
- 文本编辑器, 6-7
- 令牌粘贴运算符, 55-56
- 标记, 11
- 传输控制协议(TCP), 299
- truncateFileToOffset方法, 291
- TrustKit, 245
- iOS上的Twitter, 167-169
- Objective-C中的类型转换, 59
- 算术转换, 60-61
- 整型提升, 59-60
- 块使用的类型定义, 35-36
- Objective-C中的typedef, 57
- 与#define相比, 58
- Objective-C的类型, 13

## U
- UDP，参见统一数据报协议
- UIApplicationDelegate委托方法, 120, 122
- UI元素, 128
- 焦点, 128
- 插入, 128
- 列表, 129
- 策略, 128
- UIRefreshControl类, 230
- UIScrollViewDelegate, 230
- UITextFieldDelegate协议, 192
- UITabBarController, 120, 122
- UITableView对象, 120, 122
- UIWindow对象, 120, 122
- 伞头文件, 218, 216
- 一元运算符, 421
- 攻读本科学位, 293
- 统一数据报协议(UDP), 299
- iOS中的通用应用, 131-132
- 通用支持, 212-215, 218-220
- Unix/Linux安装, 7-8
- Objective-C的优点, 4
- 使用Objective-C, 6

## V
- 变量声明, 17-18
- 变量定义, 16-17
- Objective-C中的变量, 15-16
- 创建视频应用, 195
- 导入Brightcove Player SDK头文件, 198
- 自定义项目, 198-199
- 声明, 199-200
- 查看代码, 198
- 设置应用的音频行为, 195-198
- 构建视图控制器类声明, 198
- 构建视图控制器实现, 198
- ViewController, 235
- ViewController.h, 123





- ViewController.m, 123–124
- 视图控制器类声明，构建，198
- 视图控制器实现，构建，198
- ViewModel, 236
- VIPER, 237
- Void 类型，15

## W

- Objective-C 中的空白字符，12–13
- Windows 安装，9
- 使用 Objective-C 文件，283
  - 将数据保存到文件，290–291
  - 文件截断，291
- iOS 开发者，292
- 实习与就业预测，292–293
- 担任，291
- iPhone 程序员，293
  - 开发软件，294
- Swift
  - 293–294
  - Objective-C 类，293–294
- 攻读本科学位，293

- 获取 NSFileManager 引用，283
- 在 Objective-C 中检查，284–285
- 检查文件是否存在，284
- 比较两个文件的内容，284
- 删除文件，286
- 文件移动/重命名，285
- 创建文件副本，286
- 创建 NSFileHandle 对象，288
- 利用 NSFileManager 类管理文件，288
- NSFileHandle 文件偏移量和查找，288–289
- 使用 NSFileManager 读取和写入文件，287–288
- 建立同步连接，287–288
- 从文件读取数据，289–290
- writeData 方法，290

## X

- Xcode, 3, 35
- 安装，117–118, 170

