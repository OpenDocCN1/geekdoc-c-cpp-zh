# Gradle 构建自动化手册










## 前言

Gradle 是一个开源的构建自动化系统，其理念建立在 Apache Ant 和 Apache Maven 之上，并引入了基于 Groovy 的领域特定语言（DSL），以取代 Apache Maven 中使用的 XML 形式来声明项目配置。Gradle 使用有向无环图（“DAG”）来确定任务的运行顺序。

Gradle 的设计面向多项目构建，这些项目构建可能会变得非常庞大，并且通过智能地确定构建树的哪些部分是最新的来支持增量构建，因此任何依赖于这些部分的任务都不需要重新执行。最初的插件主要集中在 Java、Groovy 和 Scala 的开发与部署上，但更多语言和项目工作流已列入路线图。（来源：https://en.wikipedia.org/wiki/Gradle）

在本电子书中，我们提供了一系列 Gradle 示例，帮助你快速启动自己的项目。我们涵盖了广泛的主题，从安装和配置，到如何使用各种插件以及如何将 Gradle 与第三方工具集成。通过我们简单直接的教程，你将能够在最短时间内让自己的项目运行起来。

## 关于作者

Andres 是来自哥伦比亚麦德林的 Java 软件工匠，他大力倡导 DevOps 实践、RESTful Web 服务、持续集成和持续交付。Andres 正致力于改善哥伦比亚的软件流程并现代化软件文化。

## 第 1 章

### Gradle “Hello World” 教程

在本文中，我们将介绍 Gradle、其安装和配置，以及如何通过其基本概念——Gradle 任务来自动化软件开发和发布的各个阶段。

### 1.1 什么是 Gradle？

Gradle 是一个构建和自动化工具，可以自动化我们的构建、测试、部署任务等更多内容。Gradle 是 Java 技术的下一代构建系统，借鉴了 Ant 或 Maven 等旧工具的一些优势。让我们来看看：

- 允许声明性和表达性的领域特定语言（DSL）。这是一个强大的概念，因为它允许我们编写一种比 Java 更友好的自定义语言。
- 基于 Groovy。这意味着你的配置是用 Groovy 语句而不是 XML 块来编写的，从而非常容易定义要执行的任务。
- 支持 Ant 或 Maven 的旧脚本，并完全支持 Ivy 仓库基础设施。
- 它的设计旨在利用“约定优于配置”。
- 也适用于非 Java 项目。
- 易于自定义和扩展。

### 1.2 为什么选择 Gradle？我真的需要构建工具吗？

今天，我们在处理需要自动化发布流程来降低风险和故障的大型项目；像 Gradle 这样的构建系统允许你从编译到应用程序服务器部署构建一个流程。这种方法有几个优势，比如可以将时间花在项目更重要的任务上（如建模和编码功能），并将重复性任务委托给 Gradle，或者使用 Groovy 动态语言脚本（DSL）而不是过长的 XML 文件。

如果你想进行持续交付并使发布流程自动化，Gradle 是实现这些目标的一个不错工具。

### 1.3 下载 Gradle

- 编写本教程时，Gradle 当前版本为 2.3。你可以从此处下载。
- 在安装 Gradle 之前，我们需要 JDK 1.6，如果你没有，可以从此处下载。
- 因此，将文件解压到你选择的任何目录中，在本示例中，我们将 Gradle 设置在 C:/Desarrollo/Lib/gradle-2.3。

![](img/84aa7bc24ae5892800693acb8ed5f008_9_0.png)

图 1.1: Gradle 目录安装

### 1.4 设置环境变量

然后，我们需要设置环境变量以完全访问 Gradle，因此请创建 GRADLE_HOME 变量，指向你之前设置的目录。

注意：此处显示的屏幕截图来自 Windows 8。你的 Windows 版本可能有所不同。

![](img/84aa7bc24ae5892800693acb8ed5f008_10_0.png)

图 1.2: 环境变量配置逐步指南

接下来，在 PATH 变量中添加 Gradle 安装目录的 bin 目录，即 %GRADLE_HOME%\bin，这样我们就可以从任何目录运行 Gradle。

![](img/84aa7bc24ae5892800693acb8ed5f008_11_0.png)

图 1.3: PATH 变量配置

要验证 Gradle 是否安装成功，请转到控制台（cmd shell）并运行此命令：`gradle -v`

```
C:\Users\Andres>gradle -v
****************************************************************
Gradle 2.3
****************************************************************
Build time:   2015-02-16 05:09:33 UTC
Build number: none
Revision:     586be27bf26e3df1ee7676d1f2a3afd9157341274
Groovy:       2.3.9
Ant:          Apache Ant(TM) version 1.9.3 compiled on December 23 2013
JVM:          1.7.0_67 (Oracle Corporation 24.65-b04)
OS:           Windows 8.1 6.3 amd64
```

### 1.5 Hello World! Gradle

Gradle 的起点是 build.gradle 文件。任何任务或项目都从这个脚本开始。按照默认命名约定，此文件被称为 build.gradle，但我们可以为构建 Gradle 脚本定义任何名称。

在示例中，Gradle 的第一个任务名为 helloWorld，使用 Groovy 语言调用 Java 的 System.out.println 方法，并使用 Groovy 更简短的等价方法 println 在控制台打印一条简短消息。

#### build.gradle

```
task helloWorld << {
    println 'Welcome to JCG Gradle Tutorial'
}
```

要执行构建脚本，请转到保存文件的目录并执行任务，运行此命令：

gradle helloWorld，输出如下。

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle helloWorld
:helloWorld
Welcome to JCG Gradle Tutorial
BUILD SUCCESSFUL
Total time: 1.838 secs
```

### 1.6 Gradle JVM 选项

与任何基于 Java 的工具一样，Gradle 可以设置 JVM 选项来管理内存空间和其他内容。我们可以使用环境变量 GRADLE_OPTS 或 JAVA_OPTS，此配置通过设置稳定值来防止 OutOfMemoryError。例如，我们可以在 GRADLE_OPTS 变量中添加值 -Xmx512m 来设置最大内存分配池。

### 1.7 Gradle 基本概念

在 Gradle 中，我们有 2 个顶层概念，即项目（Projects）和任务（Tasks）。任何 Gradle 脚本都由一个或多个项目组成，而每个项目都由一个或多个任务组成。

- Gradle 项目是我们想要通过 Gradle 实现的任何目标，例如打包 JAR、编译 Java 项目、运行单元测试、部署应用程序。
- Gradle 任务是工作的最小单位，代表一个原子工作片段。主要目标是定义一些任务来完成一个项目。

在我们的第一个基本任务 helloWorld 中，我们可以看到发生了什么：

- 当你执行 Gradle helloWorld 时，Gradle 会在默认构建脚本 build.gradle 中查找同名任务。如果 Gradle 找到该任务，它将使用 Groovy 引擎执行代码。
- 大括号之间的每一行代码（LOC）都构成任务。
- 双 << 是定义 Gradle 任务的简写形式，其完整形式如下：

```
task helloWorld {
    doLast {
        println 'Welcome to JCG Gradle Tutorial'
    }
}
```

是的，双 << 是定义 doLast 任务块的简写形式。我们建议你使用简写方式。

Gradle 有基本命令可以帮助我们编写更易读、更整洁的代码或脚本。每个命令都有简写和完整两种运行方式。

- --help 或 -h：打印帮助消息。
- --info 或 -i：将日志级别设置为 INFO，该级别打印大量信息。
- --debug 或 -d：将 Gradle 日志级别设置为 DEBUG，这对于排查构建问题很有用。
- --quiet 或 -q：仅显示错误消息。
- tasks：显示当前构建脚本中的所有可用任务，同时也会显示插件定义的任务。
- --gui：启动 Gradle GUI。

![](img/84aa7bc24ae5892800693acb8ed5f008_13_0.png)

图 1.4: Gradle GUI





### 1.8 使用 Gradle 任务

在这篇文章中，我们只使用了最基本的任务概念，但我们能做的不仅仅是在屏幕上打印一些文本吗？

如果执行命令 Gradle tasks，我们将得到以下输出：

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle tasks -q
********************************************************
All tasks runnable from root project
********************************************************

Build Setup tasks
***************
init - Initializes a new Gradle build. [incubating]
wrapper - Generates Gradle wrapper files. [incubating]

Help tasks
******
components - Displays the components produced by root project 'Gradle Tutorial'. [incubating]
dependencies - Displays all dependencies declared in root project 'Gradle Tutorial'.
dependencyInsight - Displays the insight into a specific dependency in root project 'Gradle Tutorial'.
help - Displays a help message.
projects - Displays the sub-projects of root project 'Gradle Tutorial'.
properties - Displays the properties of root project 'Gradle Tutorial'.
tasks - Displays the tasks runnable from root project 'Gradle Tutorial'.

Other tasks
**********
helloWorld

To see all tasks and more detail, run gradle tasks --all

To see more detail about a task, run gradle help --task
```

这显示了我们执行的任务列表，包括默认任务和我们定义的其他任务。因此，Gradle 就像一个代理，执行任务来完成我们建模的项目。

#### 1.8.1 默认任务

另一个重要概念是默认任务，即如果未指定任务名时会运行的任务。像这样修改 build.gradle 脚本：

```
defaultTasks 'beforeHelloWorld'

task helloWorld << {
    println 'Welcome to JCG Gradle Tutorial'
}

task beforeHelloWorld << {
    println 'Setting the previous configuration...'
}
```

如果在控制台中运行 gradle，它将执行 beforeHelloWorld 任务。

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle
:beforeHelloWorld
Setting the previous configuration...

BUILD SUCCESSFUL

Total time: 2.685 secs
```

#### 1.8.2 任务依赖

本教程中涵盖的最基本概念是任务依赖。这是什么意思？Gradle 在执行时优先执行被依赖的任务，而不是依赖它的任务。像这样修改 build.gradle 文件：

```
defaultTasks 'beforeHelloWorld'

task helloWorld << {
    println 'Welcome to JCG Gradle Tutorial'
}

task beforeHelloWorld (dependsOn:helloWorld) << {
    println 'Setting the previous configuration...'
}
```

如果运行 gradle -q，输出将如下：

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle -q
Welcome to JCG Gradle Tutorial
Setting the previous configuration...
```

#### 1.8.3 缩写任务执行

关于 Gradle 任务的最后一个基本且有用的技巧是缩写调用。

在 Gradle 中，如果任务名称很长，我们不需要写出完整名称来执行它们，只需指定驼峰格式的首字母缩写即可执行任务。

如果运行 gradle -q hW，输出将如下：

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle -q hW
Welcome to JCG Gradle Tutorial
```

Gradle 使用正则表达式匹配任务名称（helloWorld）并执行它。

### 1.9 结论

- Gradle 结合了 Ant 和 Maven 等早期构建工具的功能，允许你创建灵活且可维护的脚本，这些脚本可与基于 Java 的技术互操作。
- 最重要的概念是任务，它们是 Gradle 中的工作单元。
- 有了预定义的任务，我们不需要手动完成所有事情。
- Gradle 是一个用户友好的框架，与其前身相比，可以非常快速地采用。

### 1.10 下载 Gradle 脚本

#### 下载

你可以在此处下载此示例的完整源代码：GradleHelloWorldTutorial

## 第 2 章

### Gradle 属性：构建和配置示例

在这个详细的 Gradle 属性教程中，我们将了解如何访问 Gradle 中的几个默认属性，以及如何设置自定义属性。此外，还将了解设置这些属性的方法以及 Gradle 如何处理它们。

### 2.1 为什么要使用 Gradle 属性？

作为开发者，我们提供可扩展且易于阅读的高质量代码；Gradle 的属性允许我们执行这些任务，在某些情况下还可以优化它们的编译和执行。

### 2.2 我们需要什么？

如前示例（Gradle Hello World Tutorial）所述，我们需要完全功能的 Gradle。请查看安装部分，然后继续本示例。

### 2.3 Gradle 属性的类型

在 Gradle 中有两种属性：系统属性和项目属性。第一种用于配置支持构建执行的 JVM，第二种用于参数化我们项目中的变量，如名称、路径和其他有用的方法。

#### 2.3.1 系统属性

我们可以通过环境变量设置这些属性，设置 GRADLE_OPTS 或 JAVA_OPTS 值来管理，例如 Java 主目录、堆和永久代空间，或 Gradle 守护进程激活。

然后，进入 Windows 用户的环境变量，将 GRADLE_OPTS 变量设置为值 -Dorg.gradle.daemon=true。

![](img/84aa7bc24ae5892800693acb8ed5f008_17_0.png)

图 2.1：Gradle 系统属性配置

使用此属性，我们激活一个 Gradle 守护进程，它加载构建所需的所有库和基本类，当我们运行 Gradle 时，只执行构建，因为 JVM 和所有其他所需库已经在运行，从而实现强大的性能提升。

看看这如何影响构建时间。

未启用守护进程。

```
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle helloworld
:helloworld
Welcome to JCG Gradle Tutorial

BUILD SUCCESSFUL

Total time: 1.889 secs
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle helloworld
:helloworld
Welcome to JCG Gradle Tutorial

BUILD SUCCESSFUL

Total time: 1.857 secs
E:\JavaCodeGeeks JCG\Gradle Tutorial>gradle helloworld
:helloworld
Welcome to JCG Gradle Tutorial

BUILD SUCCESSFUL

Total time: 1.868 secs
E:\JavaCodeGeeks JCG\Gradle Tutorial>
```

图 2.2：未启用守护进程的 Gradle 构建

已激活守护进程。

![](img/84aa7bc24ae5892800693acb8ed5f008_19_0.png)

图 2.3：已启用守护进程的 Gradle 构建

通过设置系统属性，我们可以管理所有项目的通用属性，并了解如何通过 JVM 内存管理和 Gradle 守护进程来提高性能。

此外，我们可以在控制台中使用 -D Java 命令选项设置这些属性。看看如何操作。

```
E:\JavaCodeGeeks JCG\Gradle Properties Tutorial>gradle helloWorld -Dorg.gradle.daemon=false
:helloWorld
Welcome to JCG Gradle Tutorial
BUILD SUCCESSFUL
Total time: 1.873 secs
```

还有其他一些系统属性：

- org.gradle.java.home，指定 Gradle 构建过程的 Java 主目录。
- org.gradle.jvmargs，管理 JVM 的内存设置。
- org.gradle.configureondemand，启用一种新的孵化构建模式，这是处理多项目时的高级功能，可实现更快的构建。
- org.gradle.parallel，为孵化模式启用并行模式。

### 2.4 项目属性

#### 2.4.1 Gradle 的属性，你好！

Gradle 为当前构建提供了大量默认属性列表，我们可以在控制台中运行此简单命令来打印所有属性：gradle properties。这相当于 Gradle “Hello World” 示例中的属性。

```
E:\JavaCodeGeeks JCG\Gradle Properties Tutorial>gradle properties
:properties
**************
Root project
**************
allprojects: [root project 'Gradle Properties Tutorial']
ant: org.gradle.api.internal.project.DefaultAntBuilder@3366ffbb
AntBuilderFactory: org.gradle.api.internal.project.DefaultAntBuilderFactory@7e10cc38
artifacts: org.gradle.api.internal.artifacts.dsl.DefaultArtifactHandler_Decorated4065a018
asDynamicObject: org.gradle.api.internal.ExtensibleDynamicObject@7ff37476
baseClassLoaderScope: org.gradle.api.internal.initialization.DefaultClassLoaderScope@28b66d
beforeHelloWorld: task ':beforeHelloWorld'
buildDir: E:\JavaCodeGeeks JCG\Gradle Properties Tutorial\build
buildFile: E:\JavaCodeGeeks JCG\Gradle Properties Tutorial\build.gradle
buildScriptSource: org.gradle.groovy.scripts.UriScriptSource@608ba14e
buildscript: org.gradle.api.internal.initialization.DefaultScriptHandler@65037d63
childProjects: ()
class: class org.gradle.api.internal.project.DefaultProject_Decorated
classLoaderScope: org.gradle.api.internal.initialization.DefaultClassLoaderScope@5badff26
components: []
configurationActions: org.gradle.configuration.project.DefaultProjectConfigurationActionContainer@57628clc
configurations: []
convention: org.gradle.api.internal.plugins.DefaultConvention@18740adi
defaultTasks: [beforeHelloWorld]
dependencies: org.gradle.api.internal.artifacts.dsl.dependencies.DefaultDependencyHandler_Decorated@3f5aa4b
depth: 0
description: null
ext: org.gradle.api.internal.plugins.DefaultExtraPropertiesExtension@2b90cc9
extensions: org.gradle.api.internal.plugins.DefaultConvention@18740adi
fileOperations: org.gradle.api.internal.file.DefaultFileOperations$5a6bc081
fileResolver: org.gradle.api.internal.file.BaseDirFileResolver@3e3155a8
gradle: build 'Gradle Properties Tutorial'
group: null
helloWorld: task ':helloWorld'
inheritedBuildService: org.gradle.api.internal.ExtensibleDynamicObject$InheritedDynamicObject@247eb222
logger: org.gradle.api.logging.Logging$LoggerImpl@767c9c02
logging: org.gradle.logging.internal.DefaultLoggingManager@gaed5294
modelRegistry: org.gradle.model.internal.registry.DefaultModelRegistry@49d7572c
module: org.gradle.api.internal.artifacts.ProjectBackedModule@556edb6b
name: Gradle Properties Tutorial
parent: null
parentIdentifier: null
path: :
pluginManager: org.gradle.api.internal.plugins.DefaultPluginManager_Decorated@26
```





```
lbf0a0
plugins: [org.gradle.api.plugins.HelpTasksPlugin@751f265a]
processOperations: org.gradle.api.internal.file.DefaultFileOperations@5a6bc081
project: root project 'Gradle Properties Tutorial'
projectDir: E:\JavaCodeGeeks JCG\Gradle Properties Tutorial
projectEvaluationBroadcaster: ProjectEvaluationListener broadcaster
projectEvaluator: org.gradle.configuration.project.LifecycleProjectEvaluator@70391e42
projectRegistry: org.gradle.api.internal.project.DefaultProjectRegistry@600e7a58

properties: ({...})
repositories: []
resources: org.gradle.api.internal.resources.DefaultResourceHandler@3e4eed1
rootDir: E:\JavaCodeGeeks JCG\Gradle Properties Tutorial
rootProject: root project 'Gradle Properties Tutorial'
scriptHandlerFactory: org.gradle.api.internal.initialization.DefaultScriptHandlerFactory@6867946a
scriptPluginFactory: org.gradle.configuration.DefaultScriptPluginFactory@8579ab80
1
serviceRegistryServiceFactory: org.gradle.internal.service.scopes.ProjectScopeServices$9640f76015
services: ProjectScopeServices
standardOutputCapture: org.gradle.logging.internal.DefaultLoggingManager@6aed529

state: project state 'EXECUTED'
status: release
subprojects: []
tasks: [task ':beforeHelloWorld', task ':helloWorld', task ':properties']
version: unspecified

BUILD SUCCESSFUL

Total time: 0.958 secs
```

这里有很多属性，我们只想知道如何读取默认项目属性。

#### 2.4.2 脚本中的自定义项目属性

如果我们想添加自定义属性，必须在构建脚本中使用 ext {} 块来定义它们。

```
ext {
    myFirstProperty = 'myCustomPropertyValue'
}

task showPropertiesTask << {
    println myFirstProperty
}
```

运行构建文件后，我们得到以下输出：

```
E:\JavaCodeGeeks JCG\Gradle Properties Tutorial>gradle showPropertiesTask
:showPropertiesTask
myCustomPropertyValue

BUILD SUCCESSFUL

Total time: 1.344 secs
```

#### 2.4.3 在命令行中设置属性

与其在构建脚本中设置属性（这不是一种好的做法，最佳方法是使用属性文件），我们可以使用 -P 命令行选项来添加任何自定义属性。

然后，构建脚本中有一个任务用于打印两个属性的值。

```
task showPropertiesTask << {
    println "Version: $version"
    println "Custom property: $customProperty"
}
```

使用命令 gradle -Pversion=2.3.3 -PcustomProperty=myCustomValue showPropertiesTask 运行脚本后，我们得到以下输出。

```
E:\JavaCodeGeeks\JCG\Gradle Properties Tutorial>gradle -Pversion=2.3.3 -PcustomProperty=myCustomValue showPropertiesTask
:showPropertiesTask
Version: 2.3.3
Custom property: myCustomValue

BUILD SUCCESSFUL

Total time: 2.67 secs
```

#### 2.4.4 使用外部文件设置属性

因此，我们来看看设置项目属性的最佳方式，即通过外部文件。该文件需要命名为 gradle.properties，并且应该是一个纯文本文件，属性名和其值在同一行。

我们现在在与 build.gradle 文件相同的目录中创建一个 gradle.properties 文件，内容如下：

```
gradle.properties
```

```
version = 3.0
customProperty = This value is obtained from gradle.properties
```

我们使用之前的构建脚本来显示属性，运行 gradle 脚本后，我们得到以下输出：

```
E:\JavaCodeGeeks\JCG\Gradle Properties Tutorial>gradle showPropertiesTask
:showPropertiesTask
Version: 3.0
Custom property: This value is obtained from gradle.properties

BUILD SUCCESSFUL

Total time: 0.943 secs
```

一个有用的概念是 Gradle 主目录。如果我们将 gradle.properties 放在那里，这些属性将优先于项目中的属性。在 Windows 中，此目录为 $USER_HOME/.gradle。

![](img/84aa7bc24ae5892800693acb8ed5f008_23_0.png)

图 2.4: Gradle 用户主目录属性

```
gradle.properties

version = 4.0
customProperty = This value is obtained from gradle.properties in user home
```

然后，我们在此目录中添加另一个 gradle.properties 文件并运行 gradle 构建，我们得到以下输出。

```
E:\JavaCodeGeeks JCG\Gradle Properties Tutorial>gradle showPropertiesTask
:showPropertiesTask
Version: 4.0
Custom property: This value is obtained from gradle.properties in user home
BUILD SUCCESSFUL
Total time: 1.45 secs
```

### 2.5 关键点

因此，以下是一些需要注意的提示：

- 我们可以设置 2 种类型的属性，用于调整内存管理和自定义我们的项目。
- 我们可以使用 -D 和 -P 选项在命令行中传递这两种属性。
- 在 Gradle 用户主目录的属性文件中定义的属性将覆盖项目目录中属性文件中定义的属性值。
- 我们可以在 Gradle 主用户目录或项目目录中设置 gradle 属性。
- gradle 查找属性的第一个目录是 $USER_HOME/.gradle
- 设置 Gradle 守护进程后，我们可以在构建过程中获得更好的性能。

### 2.6 下载 Gradle 脚本

下载

您可以在此处下载此示例的完整源代码：Gradle 配置属性教程

## 第 3 章

### Gradle GWT 集成示例

本示例提供了关于如何集成 Gradle 和 GWT 的完整教程。然后，我们将了解如何使用 Gradle 构建 GWT 项目以及如何在 Jetty 服务器上运行它们。

### 3.1 Gradle GWT 集成简介

GWT 是 Google 的工具包，用于使用 Java 语言开发 Ajax 应用程序，这些应用程序（如 Java EE 应用程序）需要服务器，但在此情况下，是像 Jetty 这样的轻量级 Web 服务器来运行它们。那么，为什么这里需要 Gradle 呢？Gradle 通过任务自动化简化并改进了构建过程，并允许应用程序与 IDE 解耦，从而使您的发布周期更加轻松！

在开始本示例之前，我们将介绍一些关于 Gradle 的基本主题。

#### 3.1.1 Gradle 插件

Gradle 作为构建工具，提供了一组基本任务来执行简单的编译，例如生成 war、复制文件和创建目录，但在像 GWT 这样的更复杂的项目中，我们需要添加一些插件来执行高级任务。在 gradle 构建脚本顶部添加此行后，您就可以使用另一个任务了。

```
apply plugin: 'PLUGIN_NAME'
```

对于本示例，我们需要应用各种插件，如 war、java 和 eclipse 插件；使用它们，我们可以执行以下任务：

- compileJava: 使用 javac 编译 Java 源文件。
- classes: 组装生产类目录。
- jar: 组装 JAR 文件。
- war: 生成包含所有已编译类的 war 文件。
- eclipse: 生成所有 Eclipse 文件。

#### 3.1.2 依赖管理

这是 Gradle 的一项关键功能，其主要目的是集中和自动化管理库依赖。人们认为依赖管理只是从远程源自动获取依赖，但此功能不仅仅如此，还包括自动获取依赖、检测传递依赖冲突等等。在本示例中，我们通过 DSL 声明依赖。

```
dependencies {
    compile 'com.google.gwt:gwt-user:2.7.0'
}
```

#### 3.1.3 源代码集（Java 插件）

这是 Java 插件的一个关键点，源代码集是一组一起编译的源文件。但是，对于本示例，我们需要知道对于这个 Java 插件，源代码集有一个默认配置来工作：

- Java 源代码目录：src/main/java
- 生产资源：src/main/resources
- 测试源：src/test/java
- 测试资源：src/test/resources

### 3.2 我们需要什么？

- 作为 IDE：Eclipse Luna 4.4
- Eclipse Gradle 插件（可选）
- GWT Eclipse 插件
- JDK 1.7_75 或更高版本
- Gradle 2.3
- GWT 2.7.0
- GWT Steffen Schaefer 插件（编译 GWT 插件）

我们以 Eclipse 作为首选 IDE，因此需要为 Eclipse 安装 Gradle 和 GWT 插件。为了简化集成，我们使用 GWT 插件来从 Java 文件编译为 JavaScript 文件。

### 3.3 环境配置

#### 3.3.1 Gradle 安装

首先，下载 Gradle 2.3 版本并正确设置环境变量，具体如下：



![](img/84aa7bc24ae5892800693acb8ed5f008_26_0.png)

图 3.1: Gradle 环境变量设置

#### 3.3.2 Eclipse Gradle & GWT 插件

在 Eclipse 市场中直接输入：Eclipse Integration，并安装与您的 Eclipse 版本匹配的插件（本示例中为 4.4）。

##### Eclipse 市场

选择要安装的解决方案。单击 Finish 继续安装。单击信息按钮查看详细概述和更多信息链接。

##### Eclipse (4.4) 3.6.4.RELEASE 版的 Gradle 集成

Eclipse-Integration-Gradle 项目将 Gradle 开发者工具带入 Eclipse。它附带 Spring Dashboard 作为可选组件……更多信息

由 Pivotal 提供，EPL gradle [star] 5 安装数：31.3K（上月 5,524）

##### Eclipse (3.7 - 4.3) 3.6.3.RELEASE 版的 Gradle 集成

Eclipse-Integration-Gradle 项目将 Gradle 开发者工具带入 Eclipse。它附带 Spring UAA（用户代理分析）作为可选组件……更多信息

由 Pivotal 提供，EPL gradle [star] 17 安装数：63.3K（上月 845）

##### 市场

图 3.2: Gradle Eclipse 插件

要安装 GWT 插件，您需要转到 帮助 > 安装新软件，然后添加此站点 https://dl.google.com/eclipse/plugin/4.4

![](img/84aa7bc24ae5892800693acb8ed5f008_28_0.png)

图 3.3: GWT 插件安装

请取消选中所选复选框以避免问题。

#### 3.3.3 安装和配置 GWT SDK

最后，下载 GWT 2.7 发行版并将其解压到某个目录，然后在 Eclipse 中将其设置为默认 GWT SDK。转到 窗口 > 首选项 > Google > Web 工具包，然后添加您的 GWT 并指定解压位置

![](img/84aa7bc24ae5892800693acb8ed5f008_29_0.png)

图 3.4: GWT SDK Eclipse 设置

通过这些步骤，我们完成了 Gradle 与 GWT 的集成。

### 3.4 创建 GWT 项目

首先，我们需要已经在 Eclipse 中安装了 GWT 插件。然后，使用 Eclipse 向导创建 Google Web 应用程序项目

![](img/84aa7bc24ae5892800693acb8ed5f008_30_0.png)

图 3.5: GWT Gradle 项目向导

在此步骤中，有必要取消选中 Google App Engine 复选框，因为我们不需要将此示例发布到 Google 仓库，并验证示例代码生成已被选中。之后，我们就有了一个可以使用 Gradle 构建和运行的有效 GWT 项目。

但首先，我们需要测试项目是否在 Super Dev Mode 下运行。

#### 什么是 GWT Super Dev Mode？

要在 Web 浏览器中运行 GWT 应用程序，我们需要为 Firefox 24 或 Chrome 21 等旧版本安装 gwt 插件，但如果使用此升级模式，可以在不安装烦人插件的情况下运行 GWT 应用程序。请注意，Super Dev Mode 仅适用于 GWT 2.5+

![](img/84aa7bc24ae5892800693acb8ed5f008_31_0.png)

图 3.6: GWT 运行 Super Dev Mode

然后，在您的 GWT 项目上右键单击 > 以...运行 > GWT Super Dev Mode。

即使您想以经典模式运行，也只有在 Web 浏览器中安装了 GWT 插件才能做到。这里的主要目标是测试 GWT 项目是否运行正确。

### 3.5 在 GWT 项目中设置 Gradle

要继续，我们必须创建主文件 Gradle 构建脚本，因此在项目根目录下创建一个名为 build.gradle 的新文件。

![](img/84aa7bc24ae5892800693acb8ed5f008_31_1.png)

图 3.7: Gradle 构建文件

至此，我们仅设置了工作区、GWT 项目并创建了 build.gradle 文件。接下来，我们将逐步介绍如何开发 Gradle 构建脚本以使其正常工作。

### 3.6 GWT Gradle 构建脚本（逐步说明）

build.gradle

```
apply plugin: 'war'
apply plugin: 'java'
apply plugin: 'gwt'
apply plugin: 'eclipse'
apply plugin: 'jetty'

//Java version compatibility to use when compiling Java source.
sourceCompatibility = 1.7
//Java version to generate classes for.
targetCompatibility = 1.7

//Script Version
version = '1.0'

buildscript {
    repositories {
        jcenter() //repository where to fetch gwt gradle plugin
    }
    dependencies {
        classpath 'de.richsource.gradle.plugins:gwt-gradle-plugin:0.6'
    }
}

// central repository to load the GWT library
repositories {
    mavenCentral()
}

compileJava {
    //enable incremental compilation
    options.incremental = true
}

gwt {
    gwtVersion='2.7.0'
    modules 'com.javacodegeeks.gradle.gwt.integration.build.GradleGWTIntegrationExampleJGWT'

    sourceSets {
        main {
            java {
                srcDir 'src'
            }
        }
    }

    logLevel = 'ERROR'

    minHeapSize = "512M";
    maxHeapSize = "1024M";

    superDev {
        noPrecompile=true
    }

    // The following is only needed if you don't use the Google Plugin for Eclipse.
    eclipse{
        addGwtContainer=false // Default set to true
    }
}

//Specify the deployment Port
jettyRunWar.httpPort = 8089
}
task jettyDraftWar(type: JettyRunWar) {
    dependsOn draftWar
    dependsOn.remove('war')
    webApp=draftWar.archivePath
}
```

#### 3.6.1 插件和依赖项

第一步是应用插件并设置 GWT 项目依赖项，以提供构建和部署所需的所有库和任务。

- apply plugin:'war', 基础插件，添加 war 打包任务；它提供主任务 War，用于自行组装文件。
- apply plugin:'java', 是其他插件的基础，提供构建和测试项目的功能。
- apply plugin:'gwt', 此插件由第 19 行声明的依赖项提供。此插件简化了 gwt-war 的组装过程，如果不使用它们，我们就必须执行创建目录、复制文件、编译 Java 文件等过程。
- apply plugin:'eclipse', 此插件为 Eclipse 项目提供配置任务，如果您希望在 Gradle 生成的文件和 Eclipse 项目之间进行完全同步，则很有用。
- apply plugin:'jetty', 使用此插件，我们可以直接部署 war，无需在 Eclipse 中运行配置。

BuildScript 块，此概念用于定义在执行 Gradle 构建脚本期间类加载器可用的外部依赖项。在依赖项声明中，只能使用 classpath 方法，不能使用 compile、runtime、testCompile 等配置，因为此块仅用于声明可用于类路径的外部库引用；如果您需要提供 compile 或 runtime 等配置，则需要在 BuildScript 块之外进行。

repositories 块（第 23 行）指示 Gradle 查找所需依赖项的位置，在此示例中为 Maven 中央仓库。在此示例中，获取 GWT 库并自动获取 GWT 依赖项；在脚本执行过程中，控制台会出现类似以下几行的内容。

```
Download https://jcenter.bintray.com/de/richsource/gradle/plugins/gwt-gradle-plugin/0.6/gwt-gradle-plugin-0.6.pom
Download https://jcenter.bintray.com/de/richsource/gradle/plugins/gwt-gradle-plugin/0.6/gwt-gradle-plugin-0.6.jar
Download https://repo.maven.org/maven2/com/google/gwt/gwt-codeserver/2.7.0/gwt-codeserver-2.7.0.pom
Download https://repo.maven.org/maven2/com/google/gwt/gwt-codeserver/2.7.0/gwt-codeserver-2.7.0.jar
```

#### 3.6.2 Gradle GWT 集成（构建和打包）

本文的主要目标是了解如何将 Gradle 与 GWT 集成，而此部分是关键。

在第 27 行设置 Java 文件的增量编译，为什么要使用此功能？如果您的 GWT 项目非常大，它会指示 Gradle 确切哪些输入文件与上一次执行相比已过时，并且只编译这些文件，从而提高编译性能。

在第 32 行定义的 GWT 任务是构建脚本的主方法，在此处我们需要定义正在使用的 GWT 版本，本示例为 2.7.0 发行版。在第 35 行，我们需要设置 GWT 模块的名称，如何找到它们？很简单



由 gwt.xml 文件中的包名 + 模块名组成，即 com.javacodegeeks.gradle.gwt.integration.build.GradleGWTIntegrationExampleJCG，请查看第 8 行的名称。

```
<?xml version="1.0" encoding="UTF-8"?>
<!--
When updating your version of GWT, you should also update this DTD reference,
so that your app can take advantage of the latest GWT module capabilities.
-->
<!DOCTYPE module PUBLIC "-//Google Inc.//DTD Google Web Toolkit 2.7.0//EN"
"http://gwtproject.org/dtd/2.7.0/gwt-module.dtd">
<module rename-to='gradlegwtintegrationexamplejcg'>
<!-- Inherit the core Web Toolkit stuff. -->
<inherits name='com.google.gwt.user.User'/>

<!-- Inherit the default GWT style sheet. You can change -->
<!-- the theme of your GWT application by uncommenting -->
<!-- any one of the following lines. -->
<inherits name='com.google.gwt.user.theme.clean.Clean'/>
<inherits name='com.google.gwt.user.theme.Standard'/>
<inherits name='com.google.gwt.user.theme.chrome.Chrome'/>
<inherits name='com.google.gwt.user.theme.dark.Dark'/>

<!-- Other module inherits -->

<!-- Specify the app entry point class. -->
<entry-point class='com.javacodegeeks.gradle.gwt.integration.build.client.GradleGWTIntegrationExampleJCG'/>

<!-- Specify the paths for translatable code -->
<source path='client'/>
<source path='shared'/>

<!-- allow Super Dev Mode -->
<add-linker name='xsiframe'/>
</module>
```

第 37 行的 SourceSets 是一个重要部分，因为在这里我们定义了存放类的自定义目录，但如果不这样做，Gradle 会在默认目录 'src/main/java' 中查找类。

logLevel 属性设置在控制台打印的错误级别；minHeapSize 和 maxHeapSize 设置 Java 堆空间，就像 jvm 参数所做的那样。

addGwtContainer 设置是否将 GWT_CONTAINER 添加到 Eclipse 类路径中，而不是使用 Gradle 依赖项，如果设置为 true，则与 GPE（GWT Plugin Eclipse）建立依赖，因此我们更倾向于设置为 false。

对于第 60 行的最后一个属性 httpPort，它允许我们自定义部署端口。

如果您想以草稿模式运行非生产质量版本，将使用 jettyDraftWar 任务。此任务是 JettyRunWar 的一种类型，即扩展并继承其属性。

### 3.7 运行示例

在 GWT 项目根目录（即存放 Gradle 构建脚本的位置）打开命令行 shell。

![](img/84aa7bc24ae5892800693acb8ed5f008_35_0.png)

图 3.8：Gradle GWT 控制台

运行此命令即可完成所有工作。`gradle JettyRunWar`

![](img/84aa7bc24ae5892800693acb8ed5f008_35_1.png)

图 3.9：Gradle GWT 构建与运行

如果打开部署的 URL https://localhost:8089/GradleGWTIntegrationExampleJCG/，请仔细查看应用程序的名称和端口。

![](img/84aa7bc24ae5892800693acb8ed5f008_36_0.png)

图 3.10：Gradle GWT 运行

### 3.8 关键点

#### 提示

- 您必须区分 buildScript 块与 repositories 和 dependencies 块的区别，这些是配置项，我们用它们来设置外部库的类路径、URL 仓库以及与其他库的依赖关系。
- 使用 SourceSets 设置 Java 源代码的自定义目录。Gradle 搜索源代码的默认目录是 src/main/java。
- Steffen Schäfer 开发的 Gradle-Gwt-Plugin 依赖项，它提供了所有 GWT 编译 Gradle 任务，并简化了 Gradle GWT 集成。
- 如果要使 Eclipse 项目与 GPE 兼容，必须将 addGwtContainer 设置为 true 并更新 Eclipse 中的类路径设置，否则 Eclipse GWT 项目可能会出现一些错误。
- 当我们运行 compileGwt 任务时，生成的资源（cache, draftOut, extra, gen, out, work）将分配到 root_project/build/gwt/ 目录中。
- 所有库都下载到目录：'C:\Users\Andres\.gradle\caches\modules-2\files-2.1'，即您的 Gradle 主目录，{gradle_home}/caches/modules-x/files-x.x/
- 如果出现错误，请检查目录 {gradle_home}/daemon/2.3 中的日志并尝试修复它们。（需预先激活 Gradle Daemon）
- 有关更多信息，请参阅 Gradle GWT Plugin 文档此处
- 如需了解有关 Gradle 任务和基本插件的更多信息，请参阅文档此处

### 3.9 下载 Eclipse 项目

#### 下载

您可以在此处下载本示例的完整源代码：Gradle GWT Integration Example

## 第 4 章

### Gradle SourceSets 示例

Gradle SourceSets 是 Gradle Java 插件的一个关键概念，用于定义 Java 源文件的结构。在本示例中，我们将了解如何使用此概念，通过 Gradle 属性对其进行自定义，创建新的 sourceSet，获取文档并将其组装到 JAR 中。

### 4.1 Gradle SourceSets 简介

#### 4.1.1 什么是 Gradle SourceSet？

SourceSet 是一组 Java 源文件和其他资源文件的集合，这些文件被一起编译和组装以供执行。SourceSets 的主要思想是将对项目具有共同含义的文件分组，而无需将它们分离到另一个项目中。

### 4.2 我们需要什么？

- 作为 IDE：Eclipse Luna 4.4
- Eclipse Gradle 插件
- JDK 1.7_75 或更高版本
- Gradle 2.3

但主要思想是编辑一个 `build.gradle` 脚本，您可以使用纯文本编辑器完成此操作，还应准备好一个可用于工作的 Java 项目。

### 4.3 环境配置

请设置 Gradle 环境变量并在 IDE 中安装 Gradle 插件。为了避免样板代码，请访问之前的帖子，了解如何配置 Gradle 环境。Gradle Hello World 教程 & Gradle GWT 集成示例

### 4.4 创建 Gradle 项目

转到 Eclipse 向导，然后使用 Gradle 项目向导。

![](img/84aa7bc24ae5892800693acb8ed5f008_39_0.png)

图 4.1：Gradle SourceSet 项目向导

然后，请在示例项目中选择 Java API 和 Implementation，因为这对本示例最有用，但您可以使用任何其他项目。

![](img/84aa7bc24ae5892800693acb8ed5f008_40_0.png)

图 4.2：Gradle SourceSet 示例项目

### 4.5 生成的 Build.Gradle（新 SourceSet 定义）

如果我们进入项目根目录下的 build.gradle 文件，会发现类似这样的脚本：

```
apply plugin: "java"
apply plugin: "maven"

group = "myorg"
version = 1.0

repositories {
    mavenCentral()
}

dependencies {
    apiCompliance 'commons-codec:commons-codec:1.5'

    implCompile sourceSets.api.output
    implCompile 'commons-lang:commons-lang:2.6'

    testCompile 'junit:junit:4.9'

    testCompile sourceSets.api.output
    testCompile sourceSets.impl.output
    runtime configurations.apiRuntime
    runtime configurations.implRuntime
}

sourceSets.all { set ->
    def jarTask = task("${set.name}Jar", type: Jar) {
        baseName = baseName + "-${set.name}"
        from set.output
    }

    artifacts {
        archives jarTask
    }
}

sourceSets {
    api
    impl
}

jar {
    from sourceSets.api.output
    from sourceSets.impl.output
}

uploadArchives {
    repositories {
        mavenDeployer {
            repository(url: uri("${buildDir}/repo"))

            addFilter("main") { artifact, file -> artifact.name == project.name }
            ["api", "impl"].each { type ->
                addFilter(type) { artifact, file -> artifact.name.endsWith("-${type}") }
            }

            // We now have to map our configurations to the correct maven scope for <- each pom
            ["compile", "runtime"].each { scope ->
                configuration = configurations[type + scope.capitalize()]
                ["main", type].each { pomName ->
                    pom(pomName).scopeMappings.addMapping 1, configuration, scope
                }
            }
        }
    }
}
```

因此，此脚本包含一些任务配置，请逐一查看：

- 首先，我们应用 java 和 maven 插件以使用其中定义的任务。请参阅 apply plugin 参考。
- 引用 Maven 仓库以下载编译和运行所需依赖的库。请参阅 repositories 和 dependencies 参考。
- 然后，为每个 SourceSet 动态定义一个 jar 组装任务。在第 25 行，我们定义了 2 个任务，分别名为 apiJar 和 implJar，它们都是 Jar 类型，其作用是使用 SourceSets 中包含的类组装 jar。
- 在第 35 行，我们定义了新的 SourceSets，即 api 和 impl，它们位于 src 文件夹中，在后续步骤中我们将看到如何设置自定义位置。





- 第 40 行的 Jar 方法设置了在 Jar 中组装的源，在此情况下从 api 和 impl 源集获取所有源。如果我们查看第 27 行，对于 apiJar 和 implJar 任务，它们只有 api 源或 impl 源，而没有两者，所以如果它们有依赖项，使用 Jar 时会发生编译或运行时错误。

- 最后一个方法 uploadArchives 会将此 jar 文件部署到远程 Maven 仓库。对于此示例，我们可以删除此方法。

### 4.6 源集的属性

首先，我们将添加一个任务来查看所有源集的属性，请将其添加到脚本末尾。

```
task sourceSetProperties << {
    sourceSets {
        main {
            println "java.srcDirs = ${java.srcDirs}"
            println "resources.srcDirs = ${resources.srcDirs}"
            println "java.files = ${java.files.name}"
            println "allJava.files = ${allJava.files.name}"
            println "resources.files = ${resources.files.name}"
            println "allSource.files = ${allSource.files.name}"
            println "output.classesDir = ${output.classesDir}"
            println "output.resourcesDir = ${output.resourcesDir}"
            println "output.files = ${output.files}"
        }
    }
}
```

在此任务中，我们指向默认设置的 main 源集。因此，使用命令 gradle sSP（简短调用）运行该任务，将看到以下输出：

```
C:\Users\Andres\workspaceLuna\GradleSourceSetProject>gradle sSP
:sourceSetProperties
java.srcDirs = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\main\java]
resources.srcDirs = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\main\resources]
java.files = []
allJava.files = []
resources.files = []
allSource.files = []
output.classesDir = C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\classes\main
output.resourcesDir = C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\resources\main
output.files = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\classes\main, C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\resources\main]
BUILD SUCCESSFUL
Total time: 1.169 secs
```

结果是，所有文件属性均为空，因为目录指向默认值 src/main/java。因此，要使这些属性生效，我们可以将此任务设置为 impl 或 api 源集，也可以将任何源集设置为 main 源集。如果将第 3 行中的 main 改为 impl 并再次运行该任务，将看到以下输出。

```
C:\Users\Andres\workspaceLuna\GradleSourceSetProject>gradle sSP
:sourceSetProperties
java.srcDirs = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\impl\java]
resources.srcDirs = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\impl\resources]
java.files = [DoublerImpl.java]
allJava.files = [DoublerImpl.java]
resources.files = []
allSource.files = [DoublerImpl.java]
output.classesDir = C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\classes\impl
output.resourcesDir = C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\resources\impl
output.files = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\classes\impl, C:\Users\Andres\workspaceLuna\GradleSourceSetProject\build\resources\impl]
BUILD SUCCESSFUL
Total time: 1.265 secs
```

此次 Gradle 找到了 Java 文件。

另一种策略是将 main 源集指向 src 的根目录。向源集任务添加此配置。因此，如果我们再次运行 gradle sSP 命令，main 源集将看到所有 Java 源，而不包含测试类。这就是我们自定义源集目录的方式。

```
sourceSets {
    api
    impl
    main {
        java {
            srcDir 'src/api/java'
            srcDir 'src/impl/java'
        }
    }

    test {
        java {
            srcDir 'src/test/java'
        }
    }
}
```

```
java.srcDirs = [C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\main\java, C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\api\java, C:\Users\Andres\workspaceLuna\GradleSourceSetProject\src\impl\java]
allJava.files = [Doubler.java, DoublerImpl.java]
allSource.files = [Doubler.java, DoublerImpl.java]
resources.files = []
allSource.files = [Doubler.java, DoublerImpl.java]
```

main 源集有 3 个目录，并且两个类都已包含。

### 4.7 在 JAR 文件中组装源集

如果我们想将输出类打包到新的 JAR 文件中，很简单，我们必须定义一个 Jar 类型的任务，并从 sourceSet.output 设置关键语句。在之前的步骤中我们已经定义了它们，请查看第 25 行或第 40 行的 Jar 配置。因此，如果我们运行初始动态任务 gradle apijar 和 gradle impljar，Gradle 将生成一个包含任务中定义目录的输出源的 JAR。

```
C:\Users\Andres\workspaceLuna\GradleSourceSetProject>gradle apijar
:compileApiJava UP-TO-DATE
:processApiResources UP-TO-DATE
:apiClasses UP-TO-DATE
:apiJar UP-TO-DATE
BUILD SUCCESSFUL
Total time: 0.997 secs
```

Gradle 将自动根据添加到项目的任何新源集创建 3 个新任务，在此示例中为 apiClasses、compileApiJava 和 processApiResources，但在其他情况下，将 api 更改为源集的名称。这些任务之间存在依赖关系，因此它们在 3 个步骤中所做的是编译 Java 文件、处理资源并通过将所有文件复制到其中来组装 jar，同时保持项目结构。

然后，我们组装三个可能的 Jar 文件，即：

- gradle apiJar，仅包含 api 输出源
- gradle implJar，仅包含 impl 输出源。
- gradle Jar，包含所有输出项目源。

因此，刷新项目并查看 build/libs 目录。

```
GradleSourceSetProject
  src/api/java
    doubler
      Doubler.java
  src/impl/java
    doubler.impl
      DoublerImpl.java
  src/test/java
    doubler.impl
      DoublerImplTest.java
  JRE System Library [jdk1.7.0_67]
  Gradle Dependencies
  build
    classes
    dependency-cache
    libs
      GradleSourceSetProject-1.0.jar
      GradleSourceSetProject-api-1.0.jar
      GradleSourceSetProject-impl-1.0.jar
    reports
    test-results
    tmp
  src
    api
      java
        doubler
          Doubler.java
    impl
      java
        doubler
          impl
            DoublerImpl.java
  test
  build.gradle
```

### 4.8 创建源集文档

如果我们想生成 Javadoc 文档，必须使用 javadoc 任务。此任务默认查找 main 源集，但通过属性 sourceSets.<sourceSet>.allJava，我们可以添加另一个自定义源集。接下来，将此任务添加到构建脚本中，我们可以运行命令 gradle javadoc：生成的文档位于 build/docs/javadoc。

```
javadoc {
    // but the main source set contains both api & impl sourceset, javadoc will generate <- all documentation
    source sourceSets.api.allJava
}
```

```
C:\Users\Andres\workspaceLuna\GradleSourceSetProject>gradle javadoc
:compileJava UP-TO-DATE
:processResources UP-TO-DATE
:classes UP-TO-DATE
:javadoc UP-TO-DATE

BUILD SUCCESSFUL

Total time: 1.321 secs
```

### 4.9 测试

为了运行 test 源集中包含的单元测试类，我们需要将此配置添加到 test 任务中以查看执行结果。

```
test {
    // Print in console the result of test
    afterTest { test, result ->
        println "Executing test ${test.name} [${test.className}] with result: ${result.resultType}"
    }
}
```

我们运行该任务。gradle test 并得到以下输出：

```
C:\Users\Andres\workspaceLuna\GradleSourceSetProject>gradle test
:compileApiJava UP-TO-DATE
:processApiResources UP-TO-DATE
:apiClasses UP-TO-DATE
:compileJava UP-TO-DATE
:processResources UP-TO-DATE
:classes UP-TO-DATE
:compileTestJava UP-TO-DATE
:processTestResources UP-TO-DATE
:testClasses UP-TO-DATE
:test
Executing test test (doubler.impl.DoublerImplTest) with result: SUCCESS

BUILD SUCCESSFUL

Total time: 1.596 secs
```

### 4.10 最终 Build.Gradle 源集脚本

这是脚本的最终版本。

```
/*
 * Author: Andres Cespedes
 * Date: 01 May 2015
 * Example: Gradle SourceSets Example
 * Site: www.javacodegeeks.com
 * */
apply plugin: "java"

//Script Version
version = 1.0
//Java version compatibility to use when compiling Java source.
sourceCompatibility = 1.7
//Java version to generate classes for.
targetCompatibility = 1.7

//repository where to fetch third party libraries and dependencies
repositories { mavenCentral() }

//Set a Jar task to all of SourceSets.
sourceSets.all { set ->
    def jarTask = task("${set.name}Jar", type: Jar) {
        baseName = baseName + "-${set.name}"
        from set.output
    }

    artifacts { archives jarTask }
}

//Print Main Sourceset Properties
task sourceSetsProperties << {
    sourceSets {
        main {
            println 'java.srcDirs = ${java.srcDirs}';
            println 'resources.srcDirs = ${resources.srcDirs}';
            println 'java.files = ${java.files.name}';
            println 'allJava.files = ${allJava.files.name}';
            println 'resources.files = ${resources.files.name}';
            println 'allSource.files = ${allSource.files.name}';
            println 'output.classesDir = ${output.classesDir}';
            println 'output.resourcesDir = ${output.resourcesDir}';
            println 'output.files = ${output.files}';
        }
    }
}

// SourceSets's Configuration
sourceSets {
    api
    impl
    main {
        java {
            srcDir 'src/api/java'
            srcDir 'src/impl/java'
        }
    }

    test {
        java { srcDir 'src/test/java' }
    }
}
```



```
// Compile, Test and Run dependencies
dependencies {
    apiCompile 'commons-codec:commons-codec:1.5';
    implCompile sourceSets.api.output
    implCompile 'commons-lang:commons-lang:2.6';
    testCompile 'junit:junit:4.9';
    testCompile sourceSets.api.output
    testCompile sourceSets.impl.output
    runtime configurations.apiRuntime
    runtime configurations.implRuntime
}
// JAR Task Configuration, define output the directories that make up the file.
jar {
    from sourceSets.api.output
    from sourceSets.impl.output
}
javadoc {
    // but the main sourceset contains both api & impl sourceset, javadoc will generate all documentation
    source sourceSets.api.allJava
}
test {
    // Print in console the result of test
    afterTest { test, result ->
    println 'Executing test ${test.name} [${test.className}] with result: ${result.resultType}';
    }
}
```

### 4.11 关键点

#### 提示

- Gradle SourceSet 的属性用于访问构成 SourceSet 的目录和文件。
- Java 插件为我们提供了许多基本功能，以改进开发过程。
- Gradle 有许多默认值，您需要设置适合您的项目的自定义值
- 每个任务都有许多属性，对您的需求很有用，但为了保持文章更易读，我们在此不提及
- Gradle SourceSet 概念是构建项目干净结构的绝佳工具，并将软件组件变成可管理和组装的原子片段。

### 4.12 下载 Eclipse 项目

#### 下载

您可以在此处下载此示例的完整源代码 Gradle SourceSet Project

## 第 5 章

### Gradle OSGi 插件示例：BNDTools 包集成

在本示例中，我们将讨论如何使用 Gradle 构建工具集成 OSGi 框架。这项工作包括通过 Gradle 构建脚本构建 JAR 文件并自定义清单文件，然后将其部署到 Apache Felix 等 OSGi 容器中。

### 5.1 Gradle 与 OSGi 集成简介

Gradle 是当今使用最广泛的自动化构建工具，因此将不同类型的项目与 Gradle 集成以自动化构建和发布过程几乎是必不可少的。在本示例中，我们将看到如何使用 Gradle 在 OSGi 环境中编译、构建、安装和运行包。主要目标是了解 Gradle 与 OSGi BND 工具的集成。

#### 5.1.1 基本概念

在开始示例之前，我们需要检查一些基本概念。

- Gradle：我们用于构建和自动化流程的工具。
- OSGi：用于构建 Java 模块化应用程序的框架，也是部署环境。
- BND Tools：一个框架或库集，使 OSGi 开发过程更加友好，并为我们提供许多功能来自定义 OSGi 包。OSGi 和 BND Tools 相互依赖。
- Gradle-Osgi 插件：由 Renato Athaydes 开发的 Gradle 插件，用于简化 OSGi 集成。
- Apache Felix、Eclipse Equinox：主要的 OSGi 实现，是部署 OSGi 包的容器。可以将 OSGi 包视为 war 文件，将 Apache Felix 视为 Tomcat 容器。

我希望这个示例尽可能简单，那么我们开始吧。

### 5.2 我们需要什么？

- IDE：Eclipse Luna 4.4，您可以在此处下载
- Gradle 2.x 或更高版本，您可以在此处下载 Gradle 2.5
- Java JDK 1.7_75 或更高版本，在此处下载
- BND Tools 2.4，这是一个 Eclipse 插件，我们可以在 Eclipse Marketplace 中下载
- Gradle-Osgi 插件，您可以在此处获取更多详细信息

### 5.3 环境配置

为了简化示例，我们假设您已经安装了 Eclipse、JDK、Gradle 以及两种工具的环境变量（JAVA_HOME 和 GRADLE_HOME）。

#### 如何安装 OSGi？

这是有史以来最简单的安装，您只需下载 Eclipse！Eclipse 是用于开发和发布过程的项目之一，因此 OSGi、Equinox 和 Felix 框架已作为 Eclipse 插件预安装。

下一步，安装 BND Tools Eclipse 插件。

请使用菜单从 Eclipse Marketplace 下载并安装：Help > Eclipse Marketplace > 输入“bndtools”。

![](img/84aa7bc24ae5892800693acb8ed5f008_50_0.png)

图 5.1：BND Tools Eclipse 插件安装

### 5.4 创建 OSGi 项目

使用 File > New > Other > Bndtools > Bndtools OSGi project 创建新的 OSGi 包项目

![](img/84aa7bc24ae5892800693acb8ed5f008_51_0.png)

图 5.2：BND Tools OSGi 项目

然后，输入项目名称并保持所有其他设置不变，然后单击下一步选择项目模板，在此示例中，我们默认使用 OSGi 组件开发。

![](img/84aa7bc24ae5892800693acb8ed5f008_52_0.png)

图 5.3：OSGi 项目模板

因此，当我们创建第一个 OSGi 项目时，bnd tools 会要求创建一个 cnf 项目，用于存储从外部仓库下载的所有 OSGi 配置和库。只需单击下一步并保留所有默认配置，最终我们将拥有 2 个项目：cnf（bnd tools 配置）和我们的 Gradle OSGi 项目。

![](img/84aa7bc24ae5892800693acb8ed5f008_53_0.png)

图 5.4：BND Tools CNF 项目

然后，为 Bundle Activator 定义一个包并创建一个新类，我们将其命名为 HelloActivator.java

![](img/84aa7bc24ae5892800693acb8ed5f008_54_0.png)

图 5.5：Gradle OSGi 包项目

#### HelloActivator.java

```
package com.javacodegeeks.gradle.osgi;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

public class HelloActivator implements BundleActivator {
    private BundleContext context;

    public void start(BundleContext context) throws Exception {
        System.out.println("Hello JCG, Welcome to OSGi World!!!");
        this.context = context;
    }

    /*
     * (non-Javadoc)
     * @see
     * org.osgi.framework.BundleActivator#stop(org.osgi.framework.BundleContext)
     */
    public void stop(BundleContext context) throws Exception {
        System.out.println("Goodbye JCG");
        this.context = null;
    }
}
```

### 5.5 部署 OSGi 项目

在引入 Gradle 之前的最后一步是将包部署到 OSGi 容器中，在本示例中我们使用 Apache Felix。为了实现这一点，我们需要配置 bnd.bnd 文件。

定义版本号，选择我们之前创建的 Activator。在导出包中，请选择绿色加号，并添加包含 Activator 的主包。

![](img/84aa7bc24ae5892800693acb8ed5f008_55_0.png)

图 5.6：OSGi 包内容

在运行选项卡中，我们必须配置 3 个选项。

- 核心运行时，建立用于执行的 OSGi 框架和 JDK，在此示例中选择 Apache Felix 4.0.3 和 Java 1.7。
- 运行要求，添加标题中出现的所有 4 个包，即项目本身（在此示例中为 GradleOSGiProject）、osgi.cmpn、felix.command 和 felix.shell。
- 在运行选项卡底部，在运行包配置中添加相同的包

![](img/84aa7bc24ae5892800693acb8ed5f008_56_0.png)

图 5.7：OSGi 运行 BND Tools

最后，我们可以使用 bnd.bnd 文件运行选项卡中的运行 OSGi 按钮来运行项目，输出如下。我们可以在 Apache Felix Gogo Shell 中输入 lb 查看已安装的包，因此当我们启动或停止 OSGiGradle 包时，会执行 Activator 的启动和停止方法。

```
Hello JCG, Welcome to OSGi World!!!
*************************************************
Welcome to Apache Felix Gogo

g! lb
START LEVEL 1
ID|State      |Level|Name
0|Active     |    0|System Bundle (4.4.1)
1|Active     |    1|GradleOSGiProjectIntegration (1.0.0.2015071030549)
2|Active     |    1|Apache Felix Gogo Command (0.14.0)
3|Active     |    1|Apache Felix Gogo Runtime (0.12.1)
4|Active     |    1|Apache Felix Gogo Shell (0.10.0)
g!
```

### 5.6 Gradle 集成

要“Gradle 化”OSGi 项目，我们需要创建一个 Gradle 构建脚本并正确配置它。因此，在根项目中创建一个新文件：New > File > 输入名称“build.gradle”。

这就是该文件，我们将详细查看每条指令。

```
build.gradle
```



```groovy
/*
 * Author: Andres Cespedes
 * Date: 01 July 2015
 *
 * Example: Gradle OSGi Integration Example
 * Site: www.javacodegeeks.com
 *
 */
buildscript {
    repositories {
        jcenter()
        mavenCentral()
    }
    dependencies {
        classpath "com.athaydes.gradle.osgi:osgi-run-core:1.2"
    }
}

// repositories to download external files, like Apache Felix
repositories {
    jcenter()
    mavenCentral()
}

// java version source compatibility
sourceCompatibility = 1.7

apply plugin: 'osgi-run'

// osgi-run plugin task that adds OSGi subprojects as bundle files to deploy.
runOsgi {
    bundles += subprojects
}

jar {
    manifest { // Manifest.MF file customization
        instruction 'Private-Package', 'com.javacodegeeks.gradle.osgi'
        instruction 'Bundle-Vendor', 'JavaCodeGeeks'
        instruction 'Bundle-Description', 'First OSGi Bundle Created By Gradle JCG Tutorial'
        instruction 'Bundle-Activator', 'com.javacodegeeks.gradle.osgi.HelloActivator'
        instruction 'Bundle-ManifestVersion', '2'
        instruction 'Bundle-Version', '1.0.0.$tstamp'
        instruction 'Bundle-Name', 'GradleOSGiProjectIntegration'
        instruction 'Bundle-SymbolicName', 'GradleOSGiProjectIntegration'
        instruction 'Export-Package', 'com.javacodegeeks.gradle.osgi;version="1.0.0";uses:="org.osgi.framework"'
    }
}
```

第一部分 `buildscript` 定义了用于导入 Gradle Bnd OSGi 插件的仓库和依赖项。在第 18 行，我们设置仓库以下载并导入外部库到 Gradle；这部分很重要，因为有些人认为仅在 `buildscript` 块中定义仓库就足够了，但这些库对于获取 Apache Felix 等库是必要的。这些库下载到 `%USER_HOME%/.gradle/caches/modules-2/files-2.1`。

在第 20 行，我们应用由 Renato Athaydes 开发的外部 OSGi 插件，因为 Gradle 的官方插件完全没有增加价值，并且除了自定义 Manifest 之外不添加任何任务。

第 23 行和第 27 行是脚本的主要部分：我们将项目添加到要部署的 bundle 中，然后配置 OSGi Manifest。每个 Manifest 属性都作为一条 instruction 添加。你可以查看 OSGi 文档以了解可用属性。

### 5.7 运行 Gradle OSGi 集成

集成的工作原理如下。

选择 `build.gradle` 文件并按 Ctrl+Alt+D 打开 Windows 命令行，然后执行此 Gradle 命令来运行 OSGi 环境：`gradle runOsgi` 或 `gradle rO` 作为缩写方式。

```
Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. Todos los derechos reservados.

C:\Users\Andres\workspaceLuna\GradleOSGiProject>gradle rO
:GradleOSGiProject:compileJava UP-TO-DATE
:GradleOSGiProject:processResources UP-TO-DATE
:GradleOSGiProject:classes UP-TO-DATE
:GradleOSGiProject:jar
:GradleOSGiProject:createOsgiRuntime
:GradleOSGiProject:runOsgi
****************************
Welcome to Apache Felix Gogo
>
Building 83% :>GradleOSGiProject:runOsgi|lb
g! START LEVEL 1
   ID|State      |Level|Name
   0|Active     |    0|System Bundle (4.4.0)
   1|Active     |    1|Apache Felix Gogo Command (0.14.0)
   2|Active     |    1|Apache Felix Gogo Runtime (0.12.1)
   3|Active     |    1|Apache Felix Gogo Shell (0.10.0)
> Building 83% :>GradleOSGiProject:runOsgi|install file:../GradleOSGiProject.jar
g! Bundle ID: 4
> Building 83% :>GradleOSGiProject:runOsgi
```

当 Apache Felix Gogo shell 处于活动状态时，输入 `lb` 以查看所有可用的 Bundles。如果你的 bundle 尚未出现，如何安装它？执行这个简单的命令：`install file:../GradleOSGiProject.jar`，显然要考虑你的 JAR 的名称。Apache Gogo shell 会告诉你 Bundle ID；在此示例中，它是 4。

### 5.8 测试 Gradle OSGi

Gradle 已经设置好了 OSGi 环境，因此通过执行 Apache Gogo shell 命令，我们可以在 Gradle 线程中与 OSGi Bundle 进行交互，更新 Manifest 或 Activator 本身。

![](img/84aa7bc24ae5892800693acb8ed5f008_59_0.png)

图 5.8：测试 Gradle OSGi 插件

然后，如果我们修改任何 artifact 或 Java 文件，只需在 Gradle OSGi 环境 shell 中执行 `update Bundle ID`；在此示例中，`update 5` 会给我们更新后的 Bundle。如果我们启动或停止 Bundle，可以获取更新后的消息。

在本示例的最后部分，通过执行 `headers Bundle ID` 命令（即 `headers 5`）在控制台中打印 Manifest，这对于将部署的 Bundle 与 Gradle Manifest 配置进行比较很有用。

```
> Building 83% > :GradleOSGiProject:runOsgi headers 5

g!
GradleOSGiProject (5)
****************
Bnd-LastModified = 1436938982133
Bundle-Activator = com.javacodegeeks.gradle.osgi.Activator
Bundle-ManifestVersion = 2
Bundle-Name = GradleOSGiProject
Bundle-SymbolicName = GradleOSGiProject
Bundle-Version = 1.0.0.201507150543
Created-By = 1.7.0_67 (Oracle Corporation)
Export-Package = com.javacodegeeks.gradle.osgi;version="1.0.0";uses:="org.osgi.framework"
Import-Package = org.osgi.framework;version="[1.3,2)"
Manifest-Version = 1.0
Private-Package = com.javacodegeeks.gradle.osgi
Require-Capability = osgi.ee;filter:="(&(osgi.ee=JavaSE)(version=1.7))"
Tool = Bnd-2.4.1.201501161923
> Building 83% > :GradleOSGiProject:runOsgi
```

### 5.9 关键点

#### 提示

- Gradle 官方插件对 OSGi 集成的支持较差
- Gradle-OSGi 集成的关键点是知道如何安装外部 bundles
- 非官方的 Gradle Run Osgi Bundle 插件促进了集成过程，感谢 Renato Athaydes 的工作。
- 通过 Gradle 管理 OSGi 部署可以通过自动化并将执行与 Eclipse 隔离来增强开发过程

### 5.10 下载 Eclipse 项目

这是 Gradle OSGi 插件的一个示例。

**下载**

你可以在此处下载本示例的完整源代码：Gradle OSGi Project

## 第 6 章

### Gradle Wrapper 示例

在本示例中，我们将了解如何使用 Gradle Wrapper 在开发者机器未安装 Gradle 的情况下构建项目。这是统一整个开发团队所使用 Gradle 版本的最佳实践。

### 6.1 什么是 Gradle Wrapper？

Gradle Wrapper 是一个批处理或 shell 脚本，用于下载并自动配置 Gradle 以执行任务。假设你想运行 Gradle 构建；你需要在计算机上下载并安装 Gradle。这个概念允许我们分发项目和构建配置，而无需安装 Gradle。

### 6.2 开始所需条件？

这是一个简单的示例：你只需要 Gradle 来启动并创建用于分发给其他人的基础 wrapper，但为了使其更易读，我们将使用 Eclipse。因此

- 作为 IDE：Eclipse Luna 4.4
- Eclipse Gradle 插件
- Java JDK 1.7
- Gradle 2.3 或更高版本

### 6.3 环境配置

请设置 Gradle 环境变量并在 IDE 上安装 Gradle 插件。为了避免样板代码，请访问这些展示如何配置 Gradle 环境的先前文章：Gradle Hello World 教程

### 6.4 创建 Wrapper 脚本

在 Eclipse 中，创建一个新的 Gradle 项目，然后编辑 Gradle 构建脚本。

![](img/84aa7bc24ae5892800693acb8ed5f008_62_0.png)

图 6.1：Gradle Wrapper 项目

然后，在 `build.gradle` 脚本中，我们必须添加一个类型为 `org.gradle.api.tasks.wrapper.Wrapper` 的任务，以自定义默认 wrapper 任务的配置。

```
task createGradleWrapper (type: Wrapper) {
    gradleVersion = '2.3'
    scriptFile = 'Gradle' // define a new name for Gradle
    jarFile = 'gradle-bin.jar' // JAR with files to download and invoke Gradle
    distributionUrl = 'https://services.gradle.org/distributions/gradle-2.3-bin.zip'
}
```

然后，我们可以执行此任务来生成 wrapper 文件。在 Windows 命令行中执行 `gradle createGradleWrapper` 或缩写形式 `gradle cGW`。输出如下：

```
C:\Users\Andres\workspaceLuna\GradleWrapperExample>gradle cGW
:GradleWrapperExample:createGradleWrapper UP-TO-DATE

BUILD SUCCESSFUL

Total time: 1.044 secs
C:\Users\Andres\workspaceLuna\GradleWrapperExample>
```





### 6.5 使用 Gradle Wrapper

然后，任务执行后，会在项目根目录下生成两个文件：`gradle` 和 `gradle.bat`（刷新即可看到），它们包含运行 Gradle 所需的所有逻辑和配置。

这些新文件是项目的一部分，因此将这些文件添加到版本控制中是一种良好实践，以便团队成员检出项目并使用 gradle 和 gradlew 构建脚本（如果未自定义名称），而不是使用他们自己的 Gradle 版本。

因此，要测试 Gradle Wrapper，我们添加这个简单任务，并使用 gradle 而不是 gradle 命令运行。

```
task helloWrapper << {
    println 'Welcome to JCG Gradle Wrapper Tutorial'
}
```

在 Windows 命令行中执行此命令 `gradle helloWrapper` 或缩写形式 `gradle hW`。输出如下：

```
C:\Users\Andres\workspaceLuna\GradlWrapperExample>gradle hW
:GradlWrapperExample:helloWrapper
Welcome to JCG Gradle Wrapper Tutorial

BUILD SUCCESSFUL

Total time: 1.445 secs
C:\Users\Andres\workspaceLuna\GradlWrapperExample>
```

这就是如何使用 Gradle Wrapper 构建项目，即使其他开发者未安装 Gradle。

### 6.6 关键点

#### 提示

- Gradle Wrapper 是标准化构建的良好实践
- 将 Gradle Wrapper 添加到版本控制系统中以分发给团队也是一种良好实践
- distributionUrl 属性可用于引用公司内网上的下载 URL 或自定义固定的 Gradle 版本。
- 如果通过 Gradle Wrapper 构建，PC 上安装的任何 Gradle 版本都将被忽略。
- 你将节省在每个开发者机器上安装和设置 Gradle 的时间。

### 6.7 下载 Eclipse 项目

这是 Gradle Wrapper 的示例。

#### 下载

您可以在此处下载本示例的完整源代码：Gradle Wrapper 项目

## 第 7 章

### Gradle NetBeans 示例

在本示例中，我们将解释如何将 Gradle 与 NetBeans IDE 集成，以及如何执行基本的 Gradle 任务。

### 7.1 为什么在 NetBeans IDE 中使用 Gradle？

Gradle 是一个强大的构建和自动化工具。它具有许多优势，可实现跨平台和跨 IDE 的构建脚本开发。您应该可以毫无问题地将基于 Gradle 的应用程序迁移到不同的 IDE 或持续集成服务器。

### 7.2 要求

- NetBeans IDE 8.0.2
- JDK 1.7.0_67（或更高版本）
- Gradle 2.3（或更高版本）

### 7.3 在 NetBeans IDE 中安装 Gradle 插件

本文将执行的任务很简单。要在 NetBeans IDE 中安装 Gradle，请转到 工具 > 插件 > 可用插件。

然后，输入“Gradle”并选择作者为 Attila Kelemen 的“Gradle Support”插件，然后单击 安装。

![](img/84aa7bc24ae5892800693acb8ed5f008_65_0.png)

图 7.1：Gradle NetBeans 插件

### 7.4 如何在 NetBeans 中开始使用 Gradle？

我们将假设您已在计算机上安装 Gradle；如果尚未安装，请查看此处。

在此步骤中，我们需要为 Gradle 环境设置默认配置。

然后，转到 菜单 工具 > 选项 > 杂项 > Gradle。

在此处，我们需要在 Gradle 安装类别中设置 2 个重要且关键的配置。

![](img/84aa7bc24ae5892800693acb8ed5f008_66_0.png)

图 7.2：Gradle NetBeans 插件位置

首先，单击“更改”按钮通过提供本地文件夹来设置 Gradle 安装目录，然后进行另一项配置，设置 Gradle 用户主目录；如果您是 Windows 用户，则位于 C:\Users\%USER_NAME%.gradle 文件夹。

### 7.5 创建您的第一个 Gradle 项目

在 NetBeans IDE 中，我们需要设置一个根项目才能开始工作，因此打开新建项目向导，在 Gradle 类别中选择 Gradle 根项目，单击下一步，输入项目名称和 Maven 组 ID，然后单击 完成。

![](img/84aa7bc24ae5892800693acb8ed5f008_67_0.png)

图 7.3：Gradle 根项目

现在，我们需要向根项目添加子项目并使其运行，因此重复上一步，但不要选择根项目，请选择 Gradle 子项目。然后设置根项目的位置，如下所示：

![](img/84aa7bc24ae5892800693acb8ed5f008_68_0.png)

图 7.4：Gradle 子项目

在此步骤之后，我们需要在 common.gradle 脚本中将 sourceCompatibility 属性设置为 JDK 1.6、1.7 或 1.8 级别；对于本示例，我们将其更改为 1.7。调整属性后，确保两个项目（根项目和子项目）具有相同的配置，右键单击两个项目的名称，并将所有属性设置为 Java 编译级别 1.7。

![](img/84aa7bc24ae5892800693acb8ed5f008_69_0.png)

图 7.5：Gradle 项目属性

### 7.6 测试 Gradle 项目

然后，我们需要添加一个执行控制台打印的简单类，因此在 Gradle 子项目中创建一个名为 Greeting 的包和类，仅包含一个 main 方法。

```java
package com.javacodegeeks.gradle.netbeans;

/**
 * @author Andres Cespedes
 * @since 1.7
 */
public class Greeting {

    public static void main(String[] args) {
        System.out.println("Hello World JCG in Gradle NetBeans");
    }
}
```

最后一步是将此类设置为主类，因此在子项目 HelloProject 的 build.gradle 脚本中输入不带扩展名的完整类名。build.gradle 脚本可能如下所示：

```
// Note: "common.gradle" in the root project contains additional initialization
// for this project. This initialization is applied in the "build.gradle"
// of the root project.
// NetBeans will automatically add "run" and "debug" tasks relying on the
// "mainClass" property. You may however define the property prior executing
// tasks by passing a "-PmainClass=" argument.
//
// Note however, that you may define your own "run" and "debug" task if you
// prefer. In this case NetBeans will not add these tasks but you may rely on
// your own implementation.
if ('hasProperty('mainClass')) {
    ext.mainClass = 'com.javacodegeeks.gradle.netbeans.Greeting'
}

dependencies {
    // TODO: Add dependencies here
    // but note that JUnit should have already been added in parent.gradle.
    // By default, only the Maven Central Repository is specified in
    // parent.gradle.
    //
    // You can read more about how to add dependency here:
    // https://www.gradle.org/docs/current/userguide/dependency_management.html#sec: <-
    how_to_declare_your_dependencies
}
```

因此，右键单击子项目 HelloProject，然后运行，输出将如下：

### 7.7 关键点

#### 提示

- Gradle NetBeans 插件目前仍是非官方的，但 Kelemen 已做出色工作。
- 在 NetBeans 中，Gradle 需要多项目结构，根项目是强制性的。
- 所有 Gradle 配置都需要在两个位置正确完成，以确保正常运行：Gradle 构建脚本和项目属性。

### 7.8 下载 NetBeans 项目

这是 Gradle NetBeans 插件的示例。

#### 下载

您可以在此处下载本示例的完整源代码：Gradle NetBeans 项目

## 第 8 章

### Gradle War 插件（& Tomcat）示例

在本示例中，我们将学习如何使用 Gradle War 插件和 Gradle Tomcat 插件打包 WAR 文件并将其部署到 Tomcat 服务器。

### 8.1 Gradle War 插件简介

这是一个基本的 Gradle 插件，允许将 Web 应用程序打包为 WAR 文件。该插件为我们添加了一个 war 任务，我们可以调用它，而无需自己创建 war 任务。基本上，它是一个复制文件任务，在 WAR 文件中保持项目结构，但遵循某些配置。

- src/main/java 是 Java 源文件的默认目录。我们可以通过 source sets 自定义此目录。
- src/main/webapp 是 WAR 文件内容的默认 Web 资源目录。我们可以使用 webAppDirName 属性更改该值。
- 添加 2 个依赖项配置，providedCompile 和 providedRuntime，添加到这些配置中的任何依赖项都不会打包到 WAR 文件中，因此不会复制到 WEB-INF/lib 目录。通常，在这些依赖项配置中声明的库位于容器上。

### 8.2 开始所需内容？

- IDE：Eclipse Luna 4.4
- Java JDK 1.7
- Gradle 2.3 或更高版本，已安装并配置。

但主要思路是编辑 build.gradle 脚本，您可以只使用纯文本编辑器完成此操作，此外，您还应该有一个准备好进行开发的 Java Web 项目。

### 8.3 环境配置

请设置 Gradle 环境变量并在 IDE 上安装 Gradle 插件。为避免重复，请访问之前的文章，了解如何配置 Gradle 环境：Gradle Hello World 教程





### 8.4 创建 Java Web 应用程序

在 Eclipse 中创建一个新的动态 Web 项目，转到 File > New > Dynamic Web Project，选择您的 Tomcat 容器和 Servlet 版本（本示例中为 Servlet 3.0）。

![](img/84aa7bc24ae5892800693acb8ed5f008_72_0.png)

图 8.1: Gradle Web 项目

然后，创建一个 JSP 索引文件来测试 Web 应用程序。在 WebContent 文件夹根目录下创建一个新的 index.jsp 并使用 Hello World 消息对其进行编辑。

```
index.jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "https://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>JCG Gradle War Project</title>
</head>
<body><h1>I'm deployed with Gradle on JCG War tutorial!</h1>
</body>
</html>
```

因此，项目的 web.xml 文件可能如下所示：

#### web.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee https://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
  <display-name>GradleWarAppIng</display-name>
  <welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
  </welcome-file-list>
</web-app>
```

最后一步是测试在 Tomcat 服务器上运行的动态 Web 应用程序，因此右键单击项目并选择 Run As "Run On Server" 以检查应用程序是否处于有效状态，此后我们将使用 Gradle 来执行所有任务。

### 8.5 使用 Gradle WAR 插件

在项目根目录下创建 build.gradle 文件，并对其进行配置。

#### build.gradle

```
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.bmuschko:gradle-tomcat-plugin:2.0'
    }
}

apply plugin: 'java'
apply plugin: 'war'
apply plugin: 'com.bmuschko.tomcat'

// JDK version source compatibility
sourceCompatibility = 1.7
// project version
version = '1.0'
// War file name
war.baseName = 'jcg-gradle-war-example'
// Web directory, this overrides the default value "webapp"
project.webAppDirName = 'WebContent'

repositories {
    mavenLocal()
    mavenCentral()
}

// Set source directory
sourceSets {
    main {
        java {
            srcDir 'src'
        }
    }
})
// dependencies to run on tomcat, are mandatory for tomcat plugin
dependencies {
    def tomcatVersion = '7.0.57'
    tomcat "org.apache.tomcat.embed:tomcat-embed-core:${tomcatVersion}",
    "org.apache.tomcat.embed:tomcat-embed-logging-juli:${tomcatVersion}"
    tomcat("org.apache.tomcat.embed:tomcat-embed-jasper:${tomcatVersion}") {
        exclude group: 'org.eclipse.jdt.core.compiler', module: 'ecj'
    }
}
// context where tomcat is deployed, by default localhost:8080/
tomcatRun.contextPath = '/'
tomcatRunWar.contextPath = '/'
```

逐行查看前面的文件，在第一部分中，我们定义存储库以下载所有库和依赖项。然后，我们必须应用插件来执行所有必要任务，Java 插件用于编译和复制 Java 文件，WAR 插件用于将所有文件和资源打包为 WAR 文件，Tomcat Benjamin Muschko 插件用于将生成的 WAR 部署到 Tomcat 服务器。

在第 22 行中，我们自定义 Webapp 目录值，默认情况下该值指向 webapp 文件夹。Repositories 任务用于定义下载所有依赖项和库的位置。

最后 2 部分是，sourceSets 用于设置提供类的自定义目录，默认值为 src/main/java。最后，dependencies 用于定义 Tomcat 插件所需的 Tomcat 依赖项。

### 8.6 运行示例

为了测试我们的所有工作，我们将执行这 2 个任务。

首先，在 shell 控制台上执行此任务 `gradle war` 命令。此任务将执行所有所需的编译和打包工作，之后将创建一个可部署到 Tomcat 的 WAR 文件。

```
C:\Users\Andres\workspace\luna\GradleWarPlugin>gradle war
:GradleWarPlugin:compileJava UP-TO-DATE
:GradleWarPlugin:processResources UP-TO-DATE
:GradleWarPlugin:classes UP-TO-DATE
:GradleWarPlugin:war UP-TO-DATE
BUILD SUCCESSFUL
Total time: 5.838 secs
C:\Users\Andres\workspace\luna\GradleWarPlugin>
```

GradleWarPlugin
  src
    com.javacodegeeks.war
  JRE System Library [jdk1.7.0_67]
  Apache Tomcat v7.0 [Apache Tomcat v7.0]
  build
    dependency-cache
    libs
      jcg-gradle-war-example-1.0.war
  tmp
  WebContent
    META-INF
    WEB-INF
      lib
      web.xml
    index.jsp
  build.gradle

图 8.2: Gradle War 项目最终结构

### 8.7 部署 WAR 文件

最后一项任务是将 WAR 文件部署到 Tomcat 服务器，因此在完成所有先前的工作后，我们只需在命令 shell 上执行此 Gradle 命令，即 gradle tomcatRun 或其缩写形式 gradle tR。输出如下：

```
C:\Users\Andres\workspace\luna\GradleWarPlugin>gradle tomcatRun
:GradleWarPlugin:compileJava UP-TO-DATE
:GradleWarPlugin:processResources UP-TO-DATE
:GradleWarPlugin:classes UP-TO-DATE
:GradleWarPlugin:tomcatRun
Started Tomcat Server
The Server is running at https://localhost:8080
> Building 75% > :GradleWarPlugin:tomcatRun
```

只需访问已部署的 URL https://localhost:8080

![](img/84aa7bc24ae5892800693acb8ed5f008_76_0.png)

图 8.3: 在 Tomcat 上部署的 Gradle War

检查 WAR 和 Tomcat 插件是否强大，如果我们更新任何资源（Java 文件、资源、视图），在此例中为 JSP，只需执行 `gradle tomcatRun` 任务，所有资源都将被更新和打包，使此任务成为“一键部署到生产”流程。

![](img/84aa7bc24ae5892800693acb8ed5f008_77_0.png)

图 8.4: Gradle War 部署更新

### 8.8 关键点

#### 提示

- Gradle WAR 插件提供了一个干净的工具来打包 Web 应用程序，该工具不依赖于 IDE。
- 有必要设置我们的自定义 Webapp 目录和 sourceSet 值，以确保 WAR 打包正常工作。
- Tomcat 插件具有一个嵌入式 Tomcat 服务器，允许测试 WAR 文件。如果您想将 WAR 部署到远程或外部服务器，则需要使用另一个插件。参见 cargo 插件。
- 使用 WAR 和 Tomcat 两个插件后，部署流程将变成一键式生产模式流程。

### 8.9 下载 Eclipse 项目

这是一个 Gradle WAR 插件的示例，以及如何使用 Gradle Tomcat 插件部署它。

#### 下载

您可以在此处下载本示例的完整源代码：Gradle WAR and Tomcat Plugin Project

