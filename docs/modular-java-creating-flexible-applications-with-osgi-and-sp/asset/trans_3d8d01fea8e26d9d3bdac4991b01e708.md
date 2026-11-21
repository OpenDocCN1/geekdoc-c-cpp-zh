

该 bundle 是一个 JAR 文件吗？我是在建议我们将一个 JAR 文件打包到另一个 JAR 文件中吗？

是的，我知道这听起来很奇怪，但将 JAR 文件嵌入到 OSGi bundle 中是向 OSGi 应用程序添加非 bundle 库的一种完全有效的方法。这个技巧涉及向 domain bundle 的清单中添加 Bundle-ClassPath: 标头。

Bundle-ClassPath: 标头定义了 bundle 的类路径。默认情况下，它被设置为 "."（这表示 bundle 的自身内容在类路径上），此外还包括它可能从其他 bundle 导入的任何包。但是，如果我们将 Compass JAR 文件嵌入到 domain bundle JAR 中，那么我们可以在 Bundle-ClassPath: 中添加对嵌入 JAR 的引用，Compass 就会被包含在 domain bundle 的类路径中。例如，如果我们将 Compass 放在 JAR 文件的 lib 目录下，那么我们可以将 Bundle-ClassPath: 设置为 ".,lib/compass-2.1.1.jar"。

一切听起来都很好，但也听起来像是很多工作。别担心——Pax Construct 正在使用其 pax-embed-jar 脚本执行这项任务。这个方便的小脚本将处理在 bundle 中嵌入 JAR 文件所需的一切。要嵌入 Compass JAR，请在 domain 目录中运行 pax-embed-jar：

```
domain% pax-embed-jar -g org.compass-project -a compass -v 2.1.1
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwm:domain]
[INFO]    task-segment: [org.osgi4j:maven-pax-plugin:1.4:embed-jar]
[INFO]    (aggregator-style)
[INFO] ---------------------------------------------------
[INFO] [pax:embed-jar]
[INFO] Embedding org.compass-project:compass:2.1.1 in
[INFO]   com.dudewheresmyjar.domain:bundle:1.0.0-SNAPSHOT
[INFO] ---------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ---------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 00:29:16 CST 2009
[INFO] Final Memory: 9M/17M
[INFO] ---------------------------------------------------
domain%
```

这样一来，Compass 就会被嵌入到 domain bundle 中。但是怎么做到的呢？pax-embed-jar 到底做了什么？

实际上，pax-embed-jar 并没有真正嵌入任何东西。相反，它更改了 domain 项目的几个文件，以便在构建 domain bundle 时嵌入 Compass。更具体地说，pax-embed-jar 进行了以下更改：

- 向 osgi.bnd 添加了一个 Embed-Dependency 条目。Embed-Dependency 条目声明清单应当具有一个适当的 Bundle-ClassPath: 标头，指向将在 domain bundle 中嵌入的 Compass JAR 文件。
- 向 POM 文件添加了一个 <dependency> 条目，以确保 Compass 被计为项目的依赖项。

现在当我们构建 domain bundle 时，它应该不仅包含我们的 JarInfo 类，还包含 Compass 库的内容。让我们尝试构建它：

```
domain% mvn install
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwmj.domain]
[INFO]    task-segment: [install]
[INFO]
[INFO] --------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------
[INFO] Total time: 9 seconds
[INFO] Finished at: Fri Mar 06 00:30:13 CST 2009
[INFO] Final Memory: 14M/33M
[INFO] --------------------------------------------------
domain%
```

目前为止一切顺利。让我们再次启动它，看看添加 Compass bundle 是否能使 domain bundle 启动：

```
domain% pax-provision
[INFO] Scanning for projects...
...
osgi> ss

Framework is launched.

id   State   Bundle
0    ACTIVE  org.eclipse.osgi_3.4.2.R34x_v20080826-1230
1    ACTIVE  org.eclipse.osgi.util_3.1.1.300.v20080303
2    ACTIVE  org.eclipse.osgi.services_3.1.200.v20070605
3    INSTALLED com.dudewheresmyjar.domain_1.0.0.SNAPSHOT

osgi>
```

如你所见，domain bundle 仍然无法启动。为了弄清楚发生了什么，让我们使用 Eclipse 的 diag 命令：

```
osgi> diag 3
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [3]
Direct constraints which are unresolved:
Missing imported package com.gigaspaces.datasource_0.0.0.
Missing imported package com.gigaspaces.events_0.0.0.
Missing imported package com.gigaspaces.events.batchng_0.0.0.
Missing imported package com.ibatis.sqlmap.client_0.0.0.
Missing imported package com.ibatis.sqlmap.client.event_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.impl_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.mapping.result_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.mapping.statement_0.0.0.
Missing imported package com.j_spaces.core_0.0.0.
...
```

哇！看来我们的 domain bundle 现在依赖于许多其他包，包括 Gigaspaces 和 iBATIS 等库中的包。但我不记得做过任何会导致 domain bundle 依赖这些包的更改。发生了什么？

事情正好是这样，尽管我们的 domain bundle 不需要其中任何包，但 Compass 需要。当我们将 Compass 嵌入到 domain bundle 中时，这意味着 domain bundle 必须代表嵌入的 Compass 库声明这些导入。但这是否意味着我们必须将这些其他库作为 bundle 安装到 OSGi 框架中？不一定……

默认情况下，Pax Construct 指示 BND 生成一个清单，该清单导入 bundle 所需的每个包（在此例中，还包括 bundle 中嵌入的任何库所需的包）。这就是 Equinox 无法启动 domain bundle 的原因——嵌入的 Compass 库正在要求其他 bundle 未提供的包。

不过，好消息是 Compass 的大多数依赖项都是可选的。Compass 自带对 Gigaspaces、TopLink、iBATIS 和许多其他第三方库的支持。除非我们使用 Compass 的那些部分，否则不需要在 OSGi 中安装它们。

我们需要一种方法来告诉 OSGi 框架不要要求那些包。为此，我们可以将以下指令添加到 domain bundle 的 BND 指令文件 (osgi.bnd) 中：

```
Download dwm/domain/osgi-embedded.bnd

Import-Package: *;resolution:=optional
```

这告诉 BND 导入它需要的所有包，但与默认值不同之处在于，它将这些包的解析指定为可选。换句话说，BND 将生成一个清单，告诉 OSGi 框架尝试解析这些包，但如果找不到导出它们的 bundle，也不要报错。这应该使我们能够启动 domain bundle。在重建 domain bundle（使用 mvn install）后，让我们试一下：

```
domain% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
```

Framework is launched.

| ID | 状态 | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | ACTIVE | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |

```
osgi>
```

看来这招管用了。我们的 domain bundle 已安装并启动，其中嵌入了 Compass。此时，我们准备继续开发索引服务 bundle。

等等！在 domain bundle 中嵌入 Compass 满足了 domain bundle 对 Compass 的依赖。但是，我们的索引服务 bundle 也需要使用 Compass 来向索引添加 JarFile 条目，并代表用户搜索它们。如果 Compass 嵌入在 domain bundle 中，索引服务 bundle 将无法使用它——也就是说，除非 domain bundle 也导出 Compass 包。

domain bundle 并非不能导出 Compass 包。但它可能不应该这样做，因为这会创建一种尴尬的依赖安排。如果我们后来决定升级到较新版本的 Compass，我们将不得不使用新版本重建 domain bundle，以替换旧版本。简而言之，通过在 domain bundle 中嵌入 Compass，我们牺牲了一点模块化。

在决定采用在 domain bundle 中嵌入 Compass 的方法之前，让我们看看如何通过将其包装为合适的 OSGi bundle 来使 Compass 对 domain bundle 可用。

