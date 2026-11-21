

![](img/1e753e1355d8d3dca5fccacb660e00a3_48_0.png)

图 3.1: “Dude, Where's My JAR?”应用程序的组件将被构建并部署为 OSGi 包。

- 索引包：此包是“Dude, Where's My JAR?”的核心，包含索引服务，该服务既对 JAR 文件元素进行索引，也代表用户搜索索引。它将导入域包并发布索引服务。我们将在第 5 章“OSGi 服务”，第 80 页开始构建索引包，然后在第 6 章“Spring 与 OSGi”，第 110 页再次回顾它，以了解 Spring-DM 如何简化 OSGi 服务的发布。

- Web 包：此包是我们将创建的所有包中最不寻常的一个。这是因为它与传统 WAR 文件的相似度，比与 OSGi 包的相似度更高。但我们将在第 7 章“创建 Web 包”，第 129 页了解如何将 WAR 文件部署为 OSGi 包。

在此过程中，我们还将了解如何使用片段扩展包（在第 8 章“扩展包”，第 159 页中），如何测试包（在第 4 章“使用包”，第 59 页中），以及如何执行其他 OSGi 技术，例如版本控制和热部署。

但在过于兴奋之前，我们需要对本书中将要构建的项目结构进行一些设置。

## 了解 Pax 工具

Pax Construct 只是 Pax 伞形项目下众多工具中的一个。Pax 项目* 包含十几个子项目，为 OSGi 开发提供工具和实用包。

在本章中，你将了解 Pax Construct，这是一个用于 OSGi 的开发工具包。在本书结束之前，你将看到一些其他 Pax 项目，包括以下内容：

- Pax Exam：用于在 OSGi 框架内测试包的 JUnit 扩展
- Pax Logging：OSGi 日志服务的实现
- Pax Runner：用于启动带有预定义包集的 OSGi 框架的实用程序
- Pax ConfMan：OSGi 配置管理服务的实现

* http://wiki.ops4j.org/display/ops4j/Pax

## 3.4 设置项目

由于我们要构建四个独立的包，似乎合乎逻辑的是，我们可能需要创建四个不同的项目目录，每个目录都有自己的构建说明。此外，为了能够一起构建整个包集，我们可能希望将这些项目全部组织在一个父项目下。

设置这样的项目结构是一项相当简单的工作，涉及创建一个项目目录和四个子目录（每个单独包项目一个）。然后，在每个目录中，我们需要确定源代码的位置、构建输出的位置，以及与项目相关的其他资源的位置。而且，我们需要为父项目和每个包子项目创建构建说明，可以使用 Ant 或 Maven。

创建项目目录和编写构建说明并不太复杂。但这也非常乏味且容易出错——听起来像是一项大量的工作。我有个更好的主意……

## 乔问……

## 我必须使用 Pax Construct 吗？

你其实不需要多少工具来构建 OSGi 包。事实上，你真正需要的只是一个文本编辑器、一个 Java 编译器和 Java jar 实用程序。但如果你想省去一些麻烦，应该考虑利用一些面向 OSGi 的工具。

我喜欢使用 Pax Construct，因为它简化了构建 OSGi 包的许多工作，并且它利用了 Maven，正如我之前所述，Maven 与 OSGi 有很多协同效应。我也非常喜欢 Pax Construct 的脚本化类 Rails 开发模型。最后，我决定使用 Pax Construct 并不排除使用 Eclipse PDE 或大多数其他 OSGi 开发工具的可能性。

如果 Pax Construct 不符合你的风格，请随意找到一个更适合你的 OSGi 工具。

让我向你介绍 Pax Construct，这是 OSGi 开发人员可以拥有的最实用的工具之一。Pax Construct 是一组由 Maven 插件支持的脚本，用于自动化 OSGi 项目的创建、构建和执行。在许多方面，Pax Construct 提供的脚本与开发 Ruby on Rails（或 Grails）应用程序时使用的脚本相似。它不仅为你设置项目，还帮助你管理包的清单并处理第三方依赖项，甚至将你的包部署到 OSGi 框架中。

## 安装 Pax Construct

要开始使用 Pax Construct，你需要下载脚本并将其安装在系统路径中。就我撰写本文时，Pax Construct 的当前版本是 1.4。

下载分发文件后，将其解压到系统上的一个文件夹中。然后，将解压文件夹的 bin 目录添加到系统路径中。

2. http://wiki.ops4j.org/display/ops4j/Pax+Construct
3. http://repo1.maven.org/maven2/org/ops4j/pax/construct/scripts/1.4/scripts-1.4.zip

| 脚本 | 功能 |
| :--- | :--- |
| pax-add-repository | 将 Maven 仓库添加到项目的仓库列表中。 |
| pax-clone | 克隆现有的 Pax Construct 项目，以便在其他地方重新创建。 |
| pax-create-bundle | 在 OSGi 项目或模块中创建新的包项目。 |
| pax-create-module | 在另一个模块或 OSGi 项目中创建新模块。模块是用于将相关包分组在一起的组织实体。 |
| pax-create-project | 创建新的父级 OSGi 项目。这是你将使用的第一个 Pax Construct 脚本。在它创建的项目中，你将使用其他脚本来创建新的包子项目。 |
| pax-embed-jar | 将第三方 JAR 文件嵌入包中，确保它被添加到包的类路径中。 |
| pax-import-bundle | 添加 Import-Package 指令，以确保包导入依赖包。 |
| pax-move-bundle | 将包项目移动到新目录，根据需要更新 Maven POM。 |
| pax-provision | 启动 OSGi 框架（默认为 Felix），安装项目的所有包和依赖项，并启动包。 |
| pax-remove-bundle | 从 OSGi 项目中删除包。 |
| pax-update | 检查并安装 Pax Construct 的新版本。 |
| pax-wrap-jar | 在 OSGi 项目或模块中创建包项目，将第三方 JAR 文件封装为 OSGi 包。 |

图 3.2: Pax Construct 提供多个脚本来自动化 OSGi 项目的开发。

现在你可以开始使用 Pax Construct 了。Pax Construct 提供的所有脚本均在图 3.2 中描述。

由于我们尚未设置项目，因此首先需要的脚本是 pax-create-project。我们将使用它来为“Dude, Where's My JAR?”项目奠定基础。

## 更新 Pax Construct

在我仍在编写本书时，Pax Construct 1.4 已发布，修复了与部署 Web 包相关的一个重大错误（我们将在后面第 7 章“创建 Web 包”，第 129 页中详细讨论）。为了利用此错误修复，我需要将 Pax Construct 从 1.3 版本更新到 1.4 版本。

没问题。pax-update 脚本正是为此而设。它会检查 Pax Construct 的新版本，并自动更新当前项目使用的版本。要使用它，只需在启用了 Pax Construct 的项目的命令行中键入 pax-update 即可。

## 创建顶级项目

使用 Pax Construct 创建新项目的最简单方法是在命令行中运行 pax-create-project 脚本：

```
projects% pax-create-project

pax-create-project -g groupId -a artifactId [-v version] [-o] [-- mvnOpts ...]
groupId (examples) ? com.dudewheresmyjar
artifactId (myProject) ? dwmj
version (1.0.0-SNAPSHOT) ? 1.0.0-SNAPSHOT

[INFO] Scanning for projects...
[INFO] Scanning for projects...
-------------------------------------------------------------
[INFO] Building Maven Default Project
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:create-project]
[INFO]    (aggregator-style)
-------------------------------------------------------------
[INFO] Setting property: classpath.resource.loader.class => 'org.codehaus.plexus.velocity.ContextClassLoaderResourceLoader'.
[INFO] Setting property: velocimacro.messages.on => 'false'.
[INFO] Setting property: resource.loader => 'classpath'.
[INFO] Setting property: resource.manager.logwhenfound => 'false'.
...
[INFO] Archetype created in dir: /Users/wallsc/Projects/projects/dwmj
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Thu Mar 05 23:57:34 CST 2009
[INFO] Final Memory: 10M/19M
[INFO] ------------------------------------------------------------------------
projects%
```

