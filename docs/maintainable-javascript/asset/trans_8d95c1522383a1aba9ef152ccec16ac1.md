

```
<project name="yourapp" default="build.dev">
<!-- omitted for clarity -->
<!-- main builds -->
<target name="build.release" depends="build.int,bake">
</target>
</project>
```

**build.release** 目标仅运行集成构建，然后对文件进行烘焙。你可能还希望发布构建能够处理将文件部署到服务器。在 JavaScript 的情况下，这通常作为更大的 Web 应用程序或项目部署构建过程的一部分来完成，而不是作为发布构建的一部分。不过，你完全可以包含一个任务来上传文件到服务器或执行其他分发任务。

![](img/b5952fb0eafff982c42c2013b569fa4e_198_0.png)

发布构建的另一个选择是，直接获取集成构建的输出并在部署前对其进行烘焙。这样做可以节省时间，并且（假设集成构建中没有错误）确保你部署的正是经过测试的完全相同的代码。再次强调，此选择非常依赖于具体项目，因此请务必与你的团队讨论。

## 使用 CI 系统

仅使用构建系统是创建可维护项目的一个良好第一步。下一步是将你的构建系统集成到 CI 系统中。CI 系统会根据某些操作或定期间隔自动运行构建。例如，你可能每小时运行一次构建，以将所有最新签入的文件部署到集成环境。如果失败，它可能会向开发人员发送电子邮件，要求他们修复任何问题。拥有 CI 系统是任何优秀软件项目的重要组成部分。幸运的是，有一些优秀的免费 CI 资源。

## Jenkins

Jenkins 是最广泛使用的 CI 系统之一。它是一个基于 Java 的 Web 应用程序，旨在管理多个构建。它默认与多个源代码控制仓库集成，并可以通过广泛的插件库支持几乎任何其他仓库。Jenkins 原生支持 Ant 以及 shell 脚本，这意味着你可以在 Jenkins 中重用任何现有的构建脚本。

设置 Jenkins 非常简单；只需下载最新的 WAR 文件并启动它：

```
java -jar jenkins.war
```

Jenkins 会启动一个可通过 http://localhost:8080/ 访问的 Web 服务器。在 Web 浏览器中导航到该位置，你就可以开始创建构建作业了。

作业是一组要执行的构建步骤。单击“新作业”链接来创建你的第一个作业。下一页会要求你选择要创建的作业类型。如果你只是将 Ant 用作构建系统，则选择“构建自由风格软件项目”。创建新作业后，你将被带到配置页面。

配置页面上有一些基本选项，但真正有趣的部分从页面下方开始，即“构建触发器”部分。这是你决定构建运行频率的地方。它可以在另一个构建完成后触发，按定时计划触发，或基于源代码控制的签入触发。对于主要的集成构建，你可能希望基于签入来触发构建，因此最后一个选项效果很好。“轮询 SCM”意味着 Jenkins 将轮询你的源代码控制系统（如前一部分中指定）。轮询格式与在 Linux 系统上设置 cron 作业的格式相同，因此 @hourly 适用于每小时检查一次源代码控制（参见图 20-1）。

![](img/b5952fb0eafff982c42c2013b569fa4e_199_0.png)

图 20-1. Jenkins 构建触发器

接下来，你设置作业以执行一个或多个 Ant 目标。为此，单击“添加构建步骤”按钮以显示选项下拉菜单。选择“调用 Ant”。页面上会出现一个新的构建步骤，要求你指定要执行的 Ant 目标（参见图 20-2）。

如果你将 Jenkins 与源代码控制一起使用，它会自动在根目录中找到 build.xml 文件，因此你只需指定 Ant 目标名称。例如，如果你设置集成构建，则在文本框中输入 build.int，如图 20-3 所示。

如果你在项目根目录中没有使用 build.xml 文件，或者没有将 Jenkins 与源代码控制一起使用，则单击“高级”按钮，你可以手动指定 build.xml 文件的路径。

![](img/b5952fb0eafff982c42c2013b569fa4e_200_0.png)

![](img/b5952fb0eafff982c42c2013b569fa4e_200_1.png)

之后，你可以指定在构建失败时发送电子邮件。Jenkins 允许你指定应始终用于此通知的电子邮件地址，以及向破坏构建的提交者发送电子邮件（使用源代码控制检索电子邮件地址）。构建未成功时始终发送电子邮件是个好主意（参见图 20-4）。

设置完电子邮件通知后，单击页面底部的“保存”以保存构建作业。你的构建作业现在将每小时执行一次；不过，你可以随时通过进入 Jenkins 并单击“立即构建”链接手动运行构建。

这只是对 Jenkins 和持续集成强大功能的简要介绍。使用 Jenkins 你可以做很多很多事情，例如跟踪单元测试结果、发布构建日志、设置依赖构建等。Jenkins 网站是了解各种可用选项的绝佳资源。

![](img/b5952fb0eafff982c42c2013b569fa4e_201_0.png)

图 20-4. 配置电子邮件通知

## 其他 CI 系统

CI 是一个热门的研究领域，因此不断有新解决方案涌现。以下是一些你可能想考虑的其他免费 CI 系统：

- **Continuum** 一个 Apache 项目，用于 CI，旨在与 Ant 和 Maven 配合使用。可在 http://continuum.apache.org 获取。
- **BuildBot** 一个面向工程师的基于 Python 的构建系统。可在 http://trac.buildbot.net 获取。
- **Cruise Control** 另一个基于 Java 的构建系统，作为 Web 应用程序运行。Ruby 和 .NET 移植版本也存在。可在 http://cruisecontrol.sourceforge.net 获取。
- **Gradle** 在 Ant 和 Maven 之上使用基于 Groovy 的语言进行 CI。对于非程序员来说稍微有点难使用。可在 http://www.gradle.org 获取。

## JavaScript 代码风格指南

编程语言风格指南对于软件的长期可维护性很重要。本指南基于 Java 编程语言代码约定和 Douglas Crockford 的 JavaScript 编程语言代码约定。由于我的个人经验和偏好，已做出一些修改。

### 缩进

每个缩进级别由四个空格组成。不要使用制表符。

```
// Good
if (true) {
    doSomething();
}
```

### 行长度

每行不应超过 80 个字符。如果一行超过 80 个字符，则应在运算符（逗号、加号等）之后换行。下一行应缩进两级（八个字符）。

```
// Good
doSomething(argument1, argument2, argument3, argument4,
    argument5);

// Bad: 以下行仅缩进四个空格
doSomething(argument1, argument2, argument3, argument4,
argument5);

// Bad: 在运算符之前换行
doSomething(argument1, argument2, argument3, argument4
    , argument5);
```

## 原始字面量

字符串应始终使用双引号（绝不使用单引号），并且应始终出现在单行上。绝不要使用斜杠在字符串中创建新行。

```
// Good
var name = "Nicholas";

// Bad: 单引号
var name = 'Nicholas';

// Bad: 换行到第二行
var longString = "Here's the story, of a man \
named Brady.";
```

数字应写为十进制整数、e-记法整数、十六进制整数，或小数点前后至少各有一位数字的浮点小数。绝不要使用八进制字面量。

```
// Good
var count = 10;

// Good
var price = 10.0;
var price = 10.00;

// Good
var num = 0xA2;

// Good
var num = 1e23;

// Bad: 悬空小数点
var price = 10.;

// Bad: 前导小数点
var price = .1;

// Bad: 八进制（基数 8）已弃用
var num = 010;
```

特殊值 null 应仅在以下情况下使用：

- 用于初始化以后可能会被赋予对象值的变量
- 用于与可能或可能没有对象值的已初始化变量进行比较
- 用于传递给期望对象的函数
- 用于从期望对象的函数返回

示例：

```
// Good
var person = null;

// Good
```

