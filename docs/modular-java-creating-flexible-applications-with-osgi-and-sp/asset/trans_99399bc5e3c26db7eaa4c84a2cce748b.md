

这是一个相当简单的脚本，它只是将 JAR 文件作为参数传递给 Java 的 -jar 参数。从那里，JVM 启动，加载 Pax Runner，并开始运行 OSGi 框架。

但事情远不止于此。默认情况下，Pax Runner 从同一目录中名为 runner.args 的文件读取其参数。所以，让我们启动编辑器，在 dist/src/main/etc/bin 中创建以下 runner.args 文件：

```
--platform=equinox
--repositories=file:../equinox
scan-dir:../lib
```

第一个参数 --platform=equinox 告诉 Pax Runner 我们想要使用 Equinox（而不是其默认值 Felix）。我们使用 --repositories=file:../equinox 告诉它，从我们让 assembly 插件为我们创建的迷你仓库中检索 Equinox bundle。最后，scan-dir:../lib 告诉 Pax Runner 扫描 lib 目录，并安装和启动它在那里找到的所有 bundle。

## 分发打包

既然我们已经定义了分发包的外观，现在可以让 Maven 来创建它。为此，我们需要让 Maven 运行 assembly:assembly 目标：

```
dist% mvn assembly:assembly
[INFO] Scanning for projects...
...
[INFO]
[INFO] BUILD SUCCESSFUL
...
[INFO] Total time: 36 seconds
[INFO] Finished at: Fri Mar 20 23:00:12 CDT 2009
[INFO] Final Memory: 11M/30M
...
dist%
```

Maven 完成后，target 目录中会有一个 ZIP 文件。你可以将该 ZIP 文件解压到任何想要安装应用程序的地方。不过，现在让我们先将其解压到 target 目录中进行试用：

```
dist% cd target/
target% unzip dude-1.0.0.zip
Archive:  dude-1.0.0.zip
...
dude-1.0.0%
```

```
dude/
|--bin/
|  |--start.sh
|  |--pax-runner-0.16.0.jar
|--equinox/
|  |--org/eclipse/osgi/...
|--lib/
```

图 9.1：分发 ZIP 文件的结构

解压分发包后，你会得到一个名为 dude-1.0.0 的新目录。目录内容如图 9.1 所示。

在分发目录中，我们找到三个子目录：

- bin：此目录包含 start.sh 启动脚本以及 Pax Runner JAR 文件
- equinox：此目录是 Maven 迷你仓库，包含 Pax Runner 将加载的 Equinox bundle
- lib：此目录包含我们的应用程序所需的所有其他 bundle。这包括第三方库以及我们自己的 domain、index、spider、web 和 ui bundle。

一切看起来都正常，所以让我们尝试启动应用程序。在开发时，我们会使用 pax-provision 来启动它。但这是一个生产分发包，因此我们将改用 start.sh 脚本：

```
dude-1.0.0% cd bin
bin% start.sh
```

![](img/1e753e1355d8d3dca5fccacb660e00a3_179_0.png)

Pax Runner (0.17.2) 来自 OPS4J - http://www.ops4j.org

...

osgi>

从 osgi> 提示符可以看出，一切似乎都已成功启动。你也可以发出 ss 命令来查看我们所有的 bundle 都已启动。但检查应用程序是否成功启动的最佳方法是打开网页浏览器，将其指向 http://localhost:8080/dude/。请放心试试——我等着。除非出现任何意外（毕竟这是软件，总有出乎意料的可能），你应该会看到“Dude. Where’s My JAR?”主页。

一切看起来都准备就绪。那么，让我们发布它！对吧？好吧，先抑制一下热情。我看到至少有一个我们需要解决的问题。

启动应用程序后，我们会看到熟悉的 Equinox osgi> 提示符。在开发期间这很方便，但我们不确定是否希望在生产运行时暴露它。这为捣乱者提供了走到服务器前并随意停止或卸载我们 bundle 的可能性——或者更糟，安装他们自己的 bundle 来捣乱。我们需要锁定 Equinox 控制台。

## 9.2 添加管理控制台

幸运的是，通过向 Pax Runner 参数添加 --noConsole 参数，可以非常简单地关闭 Equinox 控制台：

```
--noConsole
--platform=equinox
--repositories=file:../equinox
scan-dir:../lib
```

如果现在启动应用程序，任何坏蛋都无法访问 Equinox 控制台并对我们的应用程序造成破坏。唯一的缺点是，虽然坏人无法访问控制台，我们也无法访问。如果我们需要更新 bundle 或执行其他管理任务怎么办？

如果有办法为 OSGi 框架提供安全访问，那该多好？

### 安装 Felix Web Console

如你可能已经猜到，有一种比标准 Equinox 控制台更安全的方法来管理 OSGi 框架。Felix 项目提供了 Felix Web Console，1 它为 OSGi 提供了基于 Web 的管理控制台。

1. http://felix.apache.org/site/apache-felix-web-console.html

### 通过 Telnet 访问 Equinox 控制台

访问 Equinox 控制台的另一个选项是让它监听一个 Telnet 端口。为此，我们需要将端口号传递给 Equinox 的 -console 选项。但由于 Pax Runner 隐藏了底层 OSGi 框架的细节，因此不太明显如何设置该选项。

诀窍是将 FRAMEWORK_OPTS 设置为包含 -console 选项。例如，如果我们希望 Equinox 控制台在端口 8888 上可用，我们的 runner.args 文件可能如下所示：

```
-DFRAMEWORK_OPTS="-console 8888" --platform=equinox --repositories=file:../equinox scan-dir:../lib
```

请注意，尽管这提供了一种访问 Equinox 控制台的替代方法，但它不涉及任何形式的安全性。任何拥有 Telnet 客户端并知道端口号的人都可以访问 Equinox 控制台。

等等。我们使用的是 Equinox，而不是 Felix。如果我们不使用 Felix，如何使用 Felix Web Console？

事实证明，Felix Web Console 并不特定于 Felix OSGi 实现，可以与任何 OSGi 框架实现一起使用。这一事实证明了 OSGi bundle 在所有 OSGi 实现之间的可移植性。

要添加 Felix Web Console，你需要做的就是向 OSGi 运行时添加几个 bundle。就我们的应用程序分发而言，这意味着将这些 bundle 作为 <dependency> 添加到分发项目的 pom.xml 文件中。首先，我们需要添加 Web 控制台 bundle 本身：

下载 wmps/dal/pom.xml
```
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.webconsole</artifactId>
<version>1.2.2</version>
</dependency>
```

Web 控制台 bundle 依赖于 Felix 服务组件运行时 (SCR)、Felix 首选项服务和 Felix Shell。

因此，我们还需要将这些依赖项添加到 pom.xml：

下载 wmps/dal/pom.xml
```
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.prefs</artifactId>
<version>1.0.2</version>
</dependency>
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.scr</artifactId>
<version>1.0.6</version>
</dependency>
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.shell</artifactId>
<version>1.0.2</version>
</dependency>
```

最后，Web 控制台需要一个 Web 服务器。我们已经安装了 Jetty bundle 来为应用程序提供 Web 前端。但 Web 控制台需要的是 OSGi HTTP Service 的实现，如 OSGi Service Compendium 第 102 节所定义。Jetty 本身不实现 HTTP Service，因此不适合提供 Web 控制台服务。

幸运的是，OPS4J 的朋友们提供了 Pax Web，这是 OSGi HTTP Service 的一个实现，应该能解决问题。我们将使用以下 `<dependency>` XML 将其添加到 pom.xml：

下载 wmps/dal/pom.xml
```
<dependency>
<groupId>org.ops4j.pax.web</groupId>
<artifactId>pax-web-service</artifactId>
<version>0.5.1</version>
</dependency>
```

由于 Pax Web 不在中央 Maven 仓库中，我们还需要将 OPS4J Maven 仓库添加到分发的 pom.xml 文件中：

下载 wmps/dal/pom.xml
```
<repositories>
<repository>
<id>OPS4J</id>
<url>http://repository.ops4j.org/maven2/</url>
</repository>
</repositories>
```

