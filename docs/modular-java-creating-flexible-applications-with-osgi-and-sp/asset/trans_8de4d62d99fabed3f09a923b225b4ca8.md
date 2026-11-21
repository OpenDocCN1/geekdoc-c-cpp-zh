

## Joe 问道...

## 我该如何决定是嵌入 JAR 还是将其包装？

这是一个非常好的问题。答案归结为简单性与精细控制之间的选择。

当你包装一个 JAR 文件时，你实际上将其转换为一个 OSGi bundle。这意味着你可以在 OSGi 框架中像其他任何 bundle 一样安装、启动、停止、更新和卸载它。你只需安装一次，所有依赖的 bundle 都能使用它。

另一方面，嵌入的 JAR 只能在其被嵌入的 bundle 范围内进行管理。这意味着你不能在不重新构建承载 bundle 的情况下升级到嵌入 JAR 文件的较新版本。此外，如果多个 bundle 依赖于同一个库，那么该库的 JAR 文件必须嵌入到每个需要它的 bundle 中。

话虽如此，在 bundle 中嵌入 JAR 遵循一种熟悉的部署模型，类似于 Web 应用 WAR 文件中嵌入 JAR 文件的方式。

经验法则是，如果某个库只被一个 bundle 需要，并且你只会在依赖 bundle 的范围内管理该库，那么你可能应该将其嵌入。但如果该库被多个 bundle 需要，或者你希望在 OSGi 框架中独立于其他 bundle 来管理该库，那么将库包装并部署为完整的 bundle 可能更合理。

## 包装 JARs

处理未准备好 OSGi 的 JAR 的另一种方法是将其包装，使其包含正确的 OSGi 清单。在 Pax Construct 项目中，最简单的方法是使用 pax-wrap-jar 脚本。要包装 Compass JAR，请从顶级项目目录（dwmj 目录）运行 pax-wrap-jar，如下所示：

```
dwmj% pax-wrap-jar -g org.compass.project -a compass -v 2.1.1
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:wrap-jar] (aggregator-style)
[INFO]
...
```

```
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 00:37:50 CST 2009
[INFO] Final Memory: 10M/19M
[INFO] --------------------------------------------------------------
dwmj%
```

像大多数其他 Pax Construct 脚本一样，pax-wrap-jar 在命令行中获取 Maven 构件信息（如果你没有在命令行中输入，它会提示你输入信息）。在此示例中，我指定了组 ID（org.compass-project）、构件 ID（compass）和版本号（2.1.1）。

pax-wrap-jar 完成后，你会在 dwmj 目录下的 org.compass-project.compass 中找到一个新的 bundle 项目。你还会发现这个新项目已作为模块添加到顶级 pom.xml 文件中。但这个项目包含什么？

其实不多。它只包含一个 Maven pom.xml 文件和一个 osgi.bnd 文件。这两个文件中最有趣的是 osgi.bnd 文件：

```
Download dwmj/org/compass-project/osgi.bnd
Embed-Dependency:\
;scope=compile|runtime;type=*pom;inline=true,\
lucene-core;groupId=org.apache.lucene;inline=false
```

该文件指示 BND（通过 Pax Construct）在创建 bundle 时自动将 Compass 解包到此 bundle 中。实际上，这意味着解包 Compass JAR 文件，添加清单，然后将其重新打包为 OSGi bundle。

请注意每行末尾的反斜杠。它们用于拆分异常长的行。

现在让我们重新构建 bundle（使用 mvn install），然后再次尝试 pax-provision：

```
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO] com.dudewheresmyjar.dwmj (OSGi project)
[INFO] dwmj - plugin configuration
[INFO] dwmj - wrapper instructions
[INFO] dwmj - bundle instructions
[INFO] dwmj - imported bundles
[INFO] com.dudewheresmyjar.domain [dwmj.domain]
[INFO] org.compass-project.compass 2.1.1 [osgi]
[INFO] -------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:provision]
[INFO] (aggregator-style)
[INFO] -------------------------------------------------------------
[INFO]
...
osgi> ss
```

框架已启动。

| id | 状态 | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | INSTALLED | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 4 | INSTALLED | org.compass-project.compass_2.1.1 |

```
osgi>
```

看起来 Compass bundle 已经安装，但它和 domain bundle 都没有启动。让我们使用 Equinox 的 diag 命令来看看问题可能出在哪里：

```
osgi> diag 3
```

```
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [3]
Direct constraints which are unresolved:
Missing imported package dwmj.domain_1.0.0.SNAPSHOT.
Missing imported package org.compass.annotations_0.0.0.
Leaf constraints in the dependency chain which are unresolved:
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [4]
Missing imported package javax.transaction.ManagerEngine.result_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package javax.jdo.listener_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.hibernate.cfg_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package com.gigaspaces.events.batching_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.apache.openjpa.lib.log_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.jdom.xpath_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package net.jini.core.transaction_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.doj4j.io_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package com.j_spaces.core_0.0.0.
...
```

嗯……这看起来很眼熟。似乎 Compass bundle 无法启动，因为它依赖于几个已安装的 bundle 中未导出的第三方包。如你所记得，当我们尝试将 Compass 嵌入 domain bundle 时，我们遇到了同样的问题。这里的解决方案与之前相同，只不过我们将在包装的 Compass bundle 项目的 osgi.bnd 文件中声明可选包：

```
Download dwmj/org/compass-project/compass/osgi.bnd
Import-Package: *;resolution:=optional
```

就像在嵌入 Compass 的情况中一样，这告诉 BND 创建一个尝试导入包但如果无法导入也不报错的清单。

好吧，让我们再次构建 bundle（使用 mvn install），然后交叉手指并对其进行部署：

```
dwmj% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
Framework is launched.

id  State       Bundle
0  ACTIVE      org.eclipse.osgi_3.4.2.R34x_v20080826-1230
1  ACTIVE      org.eclipse.osgi.util_3.1.300.v20080303
2  ACTIVE      org.eclipse.osgi.services_3.1.200.v20070605
3  ACTIVE      com.dudewheresmyjar.domain_1.0.0.SNAPSHOT
4  ACTIVE      org.compass-project.compass_2.1.1
osgi>
```

瞧！看起来 Compass bundle 和我们的 domain bundle 都已成功安装并启动。Compass 能够启动是因为框架能够解析其所有必需的依赖项（实际上没有任何依赖项）。在 Compass 启动后，domain bundle 的所有必需依赖项都已解析，domain bundle 也已启动。

由于 Compass 是作为与 domain bundle 分离的 bundle 安装的，我们可以独立于应用程序中的任何其他 bundle（包括 domain bundle）来管理它。因此，与嵌入 Compass 相比，包装 Compass 为我们找回了 domain bundle 与 Compass 之间失去的模块化。出于这个原因，我认为我们应该继续使用包装的 Compass。

