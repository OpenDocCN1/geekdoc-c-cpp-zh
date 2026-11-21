

dwmj/
|-- pom.xml
|-- poms
|   |-- pom.xml
|   |-- compiled
|   |   |-- pom.xml
|   |-- wrappers
|   |   |-- pom.xml
|-- provision
    |-- pom.xml

图 3.3：pax-create-project 脚本使用基本项目结构和 Maven 2 POM 文件启动 OSGi 项目开发。

实际上，pax-create-project 使用 Maven 2 原型来创建项目结构。因此，当你不带任何参数运行 pax-create-project 时，它会提示你输入要应用于所创建项目的 Maven group ID、artifact ID 和版本号。如果你不想回答任何问题，也可以在命令行上提供这些详细信息：

```
projects% pax-create-project -g com.dudewheresmyjar -a dwmj -v 1.0.0-SNAPSHOT
```

pax-create-project 完成后，你会在 dwmj 目录中找到 Dude, Where’s My JAR? 的顶级项目。在此目录中，你会找到图 3.3 所示的目录结构。

如你所见，项目中有多个 Maven 2 pom.xml 文件。目前最重要的是顶级（就在 dwmj 目录内）的那个，它用于构建整个项目。poms 目录下的 pom.xml 文件将作为我们稍后创建的 bundle 子项目的父 POM。

至于 provision 目录中的 pom.xml 文件，Pax Construct 将使用它来决定在使用 pax-provision 脚本启动 OSGi 框架时安装哪些 bundles。由于我们才刚刚开始，里面目前内容不多。但如果你想试试，请随时立即启动 pax-provision。

```
projects% cd dwmj
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO] com.dudewheresmyjar.dwmj (OSGi project)
[INFO] dwmj - plugin configuration
[INFO] dwmj - wrapper instructions
[INFO] dwmj - bundle instructions
[INFO] dwmj - imported bundles
[INFO] --------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:provision]
(aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:provision]
[INFO]
[INFO] No bundles found!
[INFO]
[INFO] Installing /Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml to
/Users/wallsc/m2/repository/com/dudewheresmyjar/dwmj/build/deployment/
1.0.0-SNAPSHOT/deployment-1.0.0-SNAPSHOT.pom
[INFO] artifact org.ops4j.pax.runner:pax-runner: checking for updates from central
```

![](img/1e753e1355d8d3dca5fccacb660e00a3_54_0.png)

Pax Runner (0.14.1) 来自 OPS4J - http://www.ops4j.org

```
-> Using config [classpath:META-INF/runner.properties]
-> Provision from [[/Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml]]
-> Provision from [scan-pom:file:/Users/wallsc/Projects/projects/dwmj/runner/
deploy-pom.xml]
-> Using property [org.osgi.service.http.port=8080]
-> Using property [org.opsgi.service.http.port.secure=8443]
-> Using default executor
-> Downloading bundles...
-> Felix 1.2.2 : 56815 bytes @ [ 641Kb ]
-> org.osgi.compendium (4.1.0) : 514214 bytes @ [ 331Kb ]
-> org.apache.felix.shell (1.0.2) : 51390 bytes @ [ 1167Kb ]
-> org.apache.felix.shell.tui.plugin (1.0.2) : 12237 bytes @ [ 108Kb ]
-> Execution environment [J2SE-1.5]
-> Starting platform [Felix 1.2.2]. Runner has successfully finished his job!
Welcome to Felix.
--------------------------------------------------------------
```

如你所见，pax-provision 启动了 Felix。需要注意的关键是显示“未找到任何 bundles！”的那一行。这是因为我们尚未在项目中创建任何 bundles。我们很快就会讲到这一点。但首先，我想你可能有兴趣了解可以自定义项目的几种方法。（请务必发出 shutdown 命令以退出 Felix。）

## 自定义项目

项目的所有行为都包含在顶级 pom.xml 文件中。如果你在文本编辑器中打开该文件，会发现几个可以自定义项目的位置。

这是一个标准的 Maven 2 POM 文件，因此你可以向此文件添加几乎任何你会添加到其他 pom.xml 文件中的内容。我不会花时间讲解基本的 Maven 配置，但我确实想对项目做一些简单的调整，使其按我希望的方式工作。

在开发 Dude, Where’s My JAR? 的代码时，我们可能会使用 Java 5 语言结构，例如注解和泛型。但是，默认情况下，Maven 只编译 Java 1.4 级别的源代码。因此，为了让 Maven 支持 Java 5，我们将在 pom.xml 的 <build>/<plugins> 部分添加以下配置：

```
Download dwm/pom.xml

<plugin>
  <artifactId>maven-compiler-plugin</artifactId>
  <configuration>
    <source>1.5</source>
    <target>1.5</target>
  </configuration>
</plugin>
```

这告诉 Maven 编译包含 Java 5 结构的代码，并针对 Java 5 虚拟机进行编译。

你可能想做的另一更改是在运行 pax-provision 时使用不同的 OSGi 框架。如我们之前所见，pax-provision 默认使用 Felix。但你可以通过调整 --platform 参数将其更改为使用其他实现，例如 Equinox：

```
Download dwm/pom.xml

<plugin>
  <groupId>org.ops4j</groupId>
  <artifactId>maven-pax-plugin</artifactId>
  <version>1.4</version>
  <configuration>
  <provision>
  <param>--platform=equinox</param>
  <param>--profiles=minimal</param>
  </provision>
  </configuration>
  </plugin>
```

--platform 参数告诉 Pax 使用哪个 OSGi 框架。如果你宁愿使用 Knopflerfish，请随时将其设置为 knopflerfish（或简称 kf）。

最后，如果你和我一样是 Eclipse 用户，你会想要取消注释 pom.xml 末尾附近写着“取消注释以自动生成 IDE 文件”的行，保留以下 Maven 声明不被注释：

```
<execution>
<id>ide-support</id>
<goals>
<goal>eclipse</goal>
</goals>
</execution>
```

这些行指示 Pax Construct 自动生成 Eclipse 项目文件，以便你可以轻松地将 bundle 项目导入 Eclipse。除了确保所有必要的依赖项都在 Eclipse 项目类路径中之外，Pax Construct 还会确保项目具有 Eclipse 的插件开发环境（PDE）性质——因此包可见性将仅限于项目清单中导入的包。

本书其余部分的舞台现已搭好。我们已确定一个使用 OSGi 开发的示例应用程序。并且我们花点时间按功能边界将其分解为将作为 OSGi bundles 开发的片段。

为即将到来的内容做准备，我们还为 Dude, Where's My JAR? 应用程序创建了顶级项目结构。我们本可以手动设置项目，但相反，我们使用了 Pax Construct 项目提供的脚本生成了它，Pax Construct 是一个用于开发 OSGi 应用程序的开源工具包。随着我们继续完善构成应用程序的 bundles，我们将更多地使用 Pax Construct。

事实上，我们现在准备好创建应用程序的第一个 bundle 了。在下一章中，我们将创建一个简单的库 bundle，它包含应用程序的领域对象。在这样做的过程中，我们将学习一些 Pax Construct 的新技巧，并弄清楚如何处理尚未完全 OSGi 就绪的第三方库。

## 使用 Bundles

OSGi 关注模块化。而 OSGi 中的模块化单元是 bundle。如我们之前讨论过的，OSGi bundles 无非是带有清单中一些额外信息的老式 JAR 文件。

我们已经创建了几个简单的 bundles。但现在我们准备提升一个档次，开发一些更现实的 bundles，它们将共同构成 Dude, Where's My JAR? 应用程序。

在本章中，我们将为应用程序创建第一个 bundle。它将是一个简单的 bundle，仅导出一个包，并且不发布或消费任何服务。尽管它很简单，但我们将面临几个有趣的问题，包括如何处理对尚未完全 OSGi 就绪的第三方 JAR 文件的依赖。

### 4.1 创建领域 Bundle

在上一章中，我们使用 Pax Construct 的 pax-create-project 脚本为我们的应用程序创建了顶级项目。现在我们将使用 pax-create-bundle 脚本生成一个 bundle 子项目来承载应用程序中的领域对象。从 dwmj 项目目录中，执行 pax-create-bundle。1

1. 为提高可读性，我使用了一个 Unix shell 技巧，通过以反斜杠 (\) 结尾来换行长行。后续行上的问号 (?) 表示这些行是上一行的延续。如果你在 Windows 上（或者如果你只是想这样做），可以将命令及其参数输入在单行中。如果你选择使用此技巧，必须输入反斜杠，但 Unix shell 会提供问号。

