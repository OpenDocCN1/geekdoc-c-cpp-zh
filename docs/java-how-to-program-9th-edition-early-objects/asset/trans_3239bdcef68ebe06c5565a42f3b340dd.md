
window，切换到 DrawTest 目录，如同在第 23.2 节中所做的那样。进入该文件夹后，执行以下命令：

```
jar cvf DrawTest.jar *.class
```

这会在当前目录中创建一个名为 DrawTest.jar 的 JAR 文件，其中包含小程序的 .class 文件——DrawControls.class、DrawPane1.class 和 DrawTest.class。如果程序还有其他资源，你只需将存储这些资源的文件名或文件夹名添加到上述命令的末尾即可。字母 cvf 是 jar 命令的命令行选项。c 选项表示该命令应创建一个新的 JAR 文件。v 选项表示该命令应生成详细输出，以便你可以查看正在包含到 JAR 文件中的文件和目录列表。f 选项表示命令行中的下一个参数（DrawTest.jar）是新 JAR 文件的名称。图 23.11 显示了上述命令的详细输出，该输出显示文件已被放入 JAR

```
added manifest
adding: DrawControls.class (in = 2611) (out = 1488) (deflated 43%)
adding: DrawPane1.class (in = 2703) (out = 1406) (deflated 47%)
adding: DrawTest.class (in = 1170) (out = 706) (deflated 39%)
```

图 23.11 | jar 命令的输出。

## 23.7.2 DrawTest 小程序的 JNLP 文档

接下来，你必须创建一个 JNLP 文档，用于描述 JAR 文件的内容，并指定 JAR 中哪个文件是所谓的 main-class（即启动程序执行的类）。对于小程序，main-class 是扩展 JApplet 的类（即本示例中的 DrawTest）。对于应用程序，main-class 是包含 main 方法的类。DrawTest 小程序的基本 JNLP 文档如图 23.12 所示。我们将稍后描述此文档的元素。

```
<?xml version="1.0" encoding="UTF-8"?>
<jnlp>
    codebase=PathToJNLPFile
    href="DrawTest.jnlp">

    <information>
        <title>DrawTest Applet</title>
        <vendor>Oracle Corporation</vendor>
        <shortcut>
            <desktop/>
        </shortcut>
        <offline-allowed/>
    </information>

    <resources>
        <java version="1.6+"/>
        <jar href="DrawTest.jar" main="true"/>
    </resources>
```

图 23.12 | 用于启动 DrawTest 小程序的 DrawTest.jnlp 文档。（第 1 部分，共 2 部分）

```
<applet-desc
name="DrawTest"
main-class="DrawTest"
width="400"
height="400"/>
</applet-desc>
</jnlp>
```

图 23.12 | 用于启动 DrawTest 小程序的 DrawTest.jnlp 文档。（第 2 部分，共 2 部分）

## XML 概述

JNLP 文档采用可扩展标记语言（XML）编写——这是一种广泛支持的描述数据的标准。XML 常用于通过 Internet 在应用程序之间交换数据，许多应用程序现在也使用 XML 来指定配置信息——Java Web Start 的 JNLP 文档即是如此。XML 允许你为几乎任何类型的信息创建标记。这使你能够创建全新的标记语言来描述任何类型的数据，例如数学公式、软件配置指令、化学分子结构、音乐、新闻、食谱和财务报告。XML 以人类和计算机都能理解的方式描述数据。JNLP 是一种所谓的 XML 词汇，用于描述 Java Web Start 启动程序所需的信息。

XML 文档包含 **元素**，用于指定文档的结构，例如 title（第 7 行），以及表示内容（即数据）的文本，例如 DrawTest Applet（第 7 行）。XML 文档使用 **开始标记** 和 **结束标记** 来界定元素。开始标记由尖括号中的元素名称组成（例如，第 7 行和第 8 行中的 `<title>` 和 `</vendor>`）。开始标记还可能包含 **name=value** 形式的属性——例如，`jnlp` 开始标记包含属性 `href="DrawTest.jnlp"`。结束标记由尖括号中前面带有 **正斜杠 (/)** 的元素名称组成（例如，第 7 行和第 8 行中的 `</title>` 和 `</vendor>`）。元素的开始标记和结束标记括住了表示一段数据的文本（例如，第 8 行中程序的供应商——Oracle Corporation，它由 `<vendor>` 开始标记和 `</vendor>` 结束标记括住）或其他元素（例如，第 6–13 行中 information 元素内的 `title`、`vendor`、`shortcut` 和 `offline-allowed` 元素）。每个 XML 文档必须恰好有一个包含所有其他元素的 **根元素**。在图 23.12 中，`jnlp` 元素（第 2–26 行）是根元素。

## JNLP 文档：jnlp 元素

`jnlp` 元素的开始标记（第 2–4 行）有两个属性——`codebase` 和 `href`。`codebase` 属性的值是一个 URL，用于指定存储 JNLP 文档和 JAR 文件的路径——在图 23.12 中，此值指定为 `PathToJNLPFile`，因为该值取决于加载小程序的位置。`href` 属性指定启动程序的 JNLP 文件。我们将 JNLP 文件和 JAR 文件保存在 JDK 目录结构中的 DrawTest 演示小程序目录内。我们使用以下本地文件系统 URL 作为 `codebase`：

```
file:.
```

这表示代码位于当前目录（.）。通常，`codebase` 引用带有 `http://` URL 的 Web 服务器上的目录。如果你希望从 Web 服务器提供小程序或应用程序，以便用户可以在线访问，则需要正确配置 Web 服务器，如 java.sun.com/javaee/6/docs/technotes/guides/javaws/developersguide/setup.html 中所述。

## JNLP 文档：information 元素

information 元素（第 6–13 行）提供有关程序的详细信息。title 元素为程序指定标题。vendor 元素指定谁创建了该程序。这些元素的值会出现在向用户显示的 Java Web Start 安全警告和错误中。标题的值还会出现在程序运行所在窗口的标题栏中。

嵌套在 shortcut 元素中的 desktop 元素（第 9–11 行）告诉 Java Web Start 询问用户是否希望安装桌面快捷方式。如果用户接受，桌面上将出现一个图标。然后用户可以通过双击桌面图标在独立窗口中启动程序。请注意 <desktop/> 元素的语法——一种所谓的空 XML 元素。当元素的开始标记和结束标记之间没有任何内容时，该元素可以使用以 /> 结尾的单个标记来编写。

offline-allowed 元素（第 12 行）表示，一旦程序安装在用户的计算机上，即使计算机未连接到 Internet，也可以通过 Java Web Start 启动。这对于任何可以与存储在用户计算机上的文件一起使用的程序都特别有用。

## JNLP 文档：resources 元素

resources 元素（第 15–18 行）包含两个嵌套元素。java 元素列出了执行程序所需的最低 Java 版本（第 16 行），jar 元素（第 17 行）指定包含程序的 JAR 文件的位置，以及该 JAR 文件是否包含启动程序的类。可以有多个 jar 元素，如你将在下一章中看到。

## JNLP 文档：applet-desc 元素

applet-desc 元素（第 20–25 行）类似于 HTML 中的 applet 元素。applet 元素指定小程序的名称。main-class 属性指定主小程序类（即扩展 JApplet 的类）。width 和 height 属性分别指定小程序将在其中执行的窗口的宽度和高度（以像素为单位）。第 24 章讨论了用于应用程序的类似元素——application-desc。

## 使用 Java Web Start 启动小程序

你现在已准备好通过 Java Web Start 启动小程序。有几种方法可以做到这一点。你可以在包含 JNLP 文档的文件夹中，从命令窗口使用 javaws 命令，如下所示：

```
javaws DrawTest.jnlp
```

你也可以使用操作系统的文件管理器在计算机上找到 JNLP 文件，然后双击其文件名。通常，JNLP 文件通过网页上的超链接引用。图 23.13 中的 DrawTestWebpage.html 文档（已保存在与 JNLP 文件相同的目录中）包含一个锚（a）元素（第 4 行），该元素链接到 DrawTest.jnlp 文件。在网页中单击此超链接将下载 JNLP 文件（在此情况下，它是从本地文件系统加载的）并执行相应的小程序。
