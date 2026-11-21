

annotations。这是因为我们还没有将 Compass 添加为项目的依赖。让我们通过在 pom.xml 中添加 Compass 作为依赖来修复这个问题。在编辑器中打开 domain bundle 项目的 pom.xml，并将以下 `<dependency>` 添加到 `<dependencies>` 块中：

```
<dependency>
<groupId>org.compass-project</groupId>
<artifactId>compass</artifactId>
<version>2.1.1</version>
</dependency>
```

你可能在想我是怎么知道 group ID 和 artifact ID 应该是什么的。嗯，要是有某种搜索引擎能帮我们找到这些东西就好了。但既然还没有人开发出这样的工具，我是通过阅读 Compass 网站来弄清楚的。

与此同时，我还碰巧得知 Compass 不在中央 Maven 仓库中——Compass 有自己的仓库。按照典型的 Maven 做法，我们可以将以下 `<repository>` 条目添加到 pom.xml 文件中：

```
<repository>
<id>compass-project.org</id>
<name>Compass</name>
<url>http://repo.compass-project.org/url>
</repository>
```

或者，由于我们使用的是 Pax Construct，可以使用 pax-add-repository 脚本：

```
dwmj% pax-add-repository -i compass -u http://repo.compass-project.org
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:add-repository]
[INFO] (aggregator-style)
[INFO]
[INFO] [pax:add-repository]
[INFO] Adding repository http://repo.compass-project.org to
com.dudewheresmyjar.dwmj:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 00:08:57 CST 2009
[INFO] Final Memory: 9M/18M
[INFO]
-------------------------------------------------
dwmj%
```

在 Maven 中将 Compass 添加为依赖后，我们准备再次尝试构建。这次，事情似乎好了一点：

```
domain% mvn install
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwmj.domain]
[INFO]    task-segment: [install]
[INFO] ------------------------------------------------------------------------
[INFO]
...
```

就这样，我们为应用程序构建了第一个 bundle。但在过度庆祝之前，我们应该将其部署到 OSGi 框架中，看看会发生什么。

## 部署 Bundle

在第 2 章中，我们创建并部署了一个包含 activator 类的 bundle。因此，当 bundle 启动（以及停止）时，我们会立即从 bundle 中获得反馈。另一方面，domain bundle 要简单得多，不包含任何可执行代码。但这不会阻止我们将其部署到容器中并对其进行探查，以查看会发生什么。

事实证明，Pax Construct 的功能不仅限于创建项目和 bundles。Pax Construct 还附带 pax-provision 脚本，它会自动启动 OSGi 框架并部署项目关联的所有 bundles。要试一试，请从顶级项目目录运行它：

```
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO]   com.dudewheresmyjar.dwmj (OSGi project)
[INFO]   dwmj - plugin configuration
[INFO]   dwmj - wrapper instructions
[INFO]   dwmj - bundle instructions
[INFO]   dwmj - imported bundles
[INFO]   com.dudewheresmyjar.domain [dwmj.domain]
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:provision (aggregator-style)]
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:provision]
[INFO] Installing /Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml to
/Users/wallsc/.m2/repository/com/dudewheresmyjar/dwmj/build/
deployment/1.0.0-SNAPSHOT/deployment-1.0.0-SNAPSHOT.pom
```

## Pax Runner

来自 OPS4j 的 Pax Runner (0.14.1) - http://www.ops4j.org

```
-> Using config [classpath:META-INF/runner.properties]
-> Provision from [/Users/wallsc/Projects/projects/dwm/runner/deploy-pom.xml]
-> Provision from [scan-pom:file:/Users/wallsc/Projects/projects/dwm/runner/deploy-pom.xml]
-> Using property [org.osgi.service.http.port=8080]
-> Using property [org.osgi.service.http.port.secure=8443]
-> Installing bundle [[filename=mvn:com.dudewheresmyjar.domain/1.0.0-SNAPSHOT,
startlevel=null,shouldStart=true,shouldUpdate=false]]
-> Installing bundle [[filename=mvn:org.compass.project/compass/2.1.1,
startlevel=null,shouldStart=true,shouldUpdate=false]]
-> Using default executor
-> Downloading bundles...
-> mvn:com.dudewheresmyjar.domain/1.0.0-SNAPSHOT : 4186 bytes @ [ 2093Kbps ]
-> mvn:org.compass-project/compass/2.1.1 : 2195374 bytes @ [ 6290Kbps ]
-> Execution environment [J2SE-1.5]
-> Starting platform [Equinox 3.4.1]. Runner has successfully finished his job!
```

osgi>

在底层，pax-provision 使用另一个 Pax 项目 Pax Runner 来完成其脏活累活。Pax Runner 负责下载 OSGi 框架（在此例中为 Equinox 3.4.0），启动它，然后安装并启动一组 bundles。当与 Pax Construct 一起使用时，该组 bundles 由 Pax Construct 管理的 OSGi 项目中的 bundle 项目和依赖集合确定。

请注意，一旦 Pax Runner 完成任务，我们就会见到老朋友 osgi> 提示符。让我们使用它来查看部署了什么：

```
osgi> ss
```

Framework is launched.

| ID | 状态 | Bundle |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | 活动 | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | 活动 | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | 已安装 | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 4 | 活动 | org.compass-project.compass_2.1.1 |

```
osgi>
```

看来，除了几个核心 Equinox bundle 之外，Pax Runner 还安装了我们的 domain bundle（id=3）和 Compass（id=4）。这真聪明：Pax Runner 不仅知道要安装我们的 bundle，还能从 Maven POM 中推断出我们还需要 Compass。

我们的 bundle 已安装，一切看起来都正常，除了我们的 bundle 不是活动状态。嗯。为什么 Pax Runner 没有像对待其他 bundle 那样为我们启动它呢？算了，让我们自己启动它：

```
osgi> start 3
org.osgi.framework.BundleException: The bundle could not be resolved. Reason: Missing Constraint: Import-Package: org.compass.annotations; version="0.0.0"
 at org.eclipse.osgi.framework.internal.core.BundleHost.startWorker
 at org.eclipse.osgi.framework.internal.core.AbstractBundle.start
 at org.eclipse.osgi.framework.internal.core.AbstractBundle.start
 at org.eclipse.osgi.framework.internal.core.FrameworkCommandProvider._start
 at sun.reflect.NativeMethodAccessorImpl.invoke0
 at sun.reflect.NativeMethodAccessorImpl.invoke
 at sun.reflect.DelegatingMethodAccessorImpl.invoke
 at java.lang.reflect.Method.invoke
...
 osgi>
```

哇！这出乎意料。显然，我们的 bundle 无法启动，因为它找不到 org.compass.annotations 包。真奇怪……我不记得在 bundle 的清单中添加过 Import-Package: 头。无论如何，如果我们的 bundle 正在导入该包，你不觉得 Compass bundle 应该导出它吗？让我们看看 Compass bundle 提供了什么来检查一下：

```
osgi> bundle 4
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Id=4, Status=ACTIVE Data Root=/Users/wallsc/Projects/projects/dwmj/runner/
equinox/org.eclipse.osgi/bundles/4/data
No registered services.
No services in use.
No exported packages
No imported packages
No fragment bundles
Named class space
org.compass-project.compass; bundle-version="2.1.1"[provided]
No required bundles
osgi>
```

"No exported packages" 行看起来是问题的根源。事实上，Compass bundle 目前看起来几乎没什么用。看来我们需要修改 Compass bundle 的清单，以便能够访问其内容。

## 4.2 应对非 bundle 依赖

在完美的世界里，披萨会被归类为健康食品，我们会用无线电源为笔记本电脑供电，所有 JAR 文件都已经是 OSGi bundle 了。

不幸的是，这并非理想世界，你遇到的每个 JAR 文件都不是完整的 OSGi bundle。事实上，大量你可能想在应用程序中使用的库都没有合适的 OSGi 启用 MANIFEST.MF 文件。

我们已经遇到一个不是 OSGi bundle 的 JAR 文件的例子：Compass。实际上，Compass 2.1.1 JAR 文件确实包含带有 Bundle-SymbolicName: 头的清单（这满足了 OSGi bundle 的最低要求）。然而，奇怪的是，虽然 Compass JAR 有合适的 OSGi 清单，但它似乎不完整。这是因为 Compass 清单没有导出任何包。因此，尽管我们可以将 Compass 作为 bundle 安装到 OSGi 框架中，但我们无法使用它包含的任何类、接口或注解。所以，尽管存在 Bundle-SymbolicName: 头，我们仍需要将 Compass 当作非 bundle JAR 文件来处理。

虽然我们不在完美的世界里开发软件，但如果你的基于 OSGi 的应用程序依赖于不提供 OSGi bundle 的库，也不要失去希望。修复 Compass bundle 的一种方法是将其展开，编辑其清单，然后将内容重新组装回新的 JAR 文件。但这似乎有点极端，尤其是如果是手动操作的话。

相反，让我们考虑两种不那么极端的方法，将非 bundle JAR 引入我们的 OSGi 应用程序：

- 将 JAR 文件嵌入需要它们的 bundle 中。
- 使用 OSGi 清单封装 JAR 文件。

让我们看看如何使用每种技术，以便能够在我们的应用程序中使用 Compass。

### 嵌入 JAR

在 OSGi 应用程序中使用非 bundle JAR 的第一个选项是直接将 JAR 文件嵌入 bundle 中。但等等。难道不是

