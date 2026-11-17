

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

## 2.4.2 脚本中的自定义项目属性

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

## 2.4.3 在命令行中设置属性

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

## 2.4.4 使用外部文件设置属性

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

## 2.5 关键点

因此，以下是一些需要注意的提示：

- 我们可以设置 2 种类型的属性，用于调整内存管理和自定义我们的项目。
- 我们可以使用 -D 和 -P 选项在命令行中传递这两种属性。
- 在 Gradle 用户主目录的属性文件中定义的属性将覆盖项目目录中属性文件中定义的属性值。
- 我们可以在 Gradle 主用户目录或项目目录中设置 gradle 属性。
- gradle 查找属性的第一个目录是 $USER_HOME/.gradle
- 设置 Gradle 守护进程后，我们可以在构建过程中获得更好的性能。

## 2.6 下载 Gradle 脚本

下载

您可以在此处下载此示例的完整源代码：Gradle 配置属性教程

## 第 3 章

## Gradle GWT 集成示例

本示例提供了关于如何集成 Gradle 和 GWT 的完整教程。然后，我们将了解如何使用 Gradle 构建 GWT 项目以及如何在 Jetty 服务器上运行它们。

### 3.1 Gradle GWT 集成简介

GWT 是 Google 的工具包，用于使用 Java 语言开发 Ajax 应用程序，这些应用程序（如 Java EE 应用程序）需要服务器，但在此情况下，是像 Jetty 这样的轻量级 Web 服务器来运行它们。那么，为什么这里需要 Gradle 呢？Gradle 通过任务自动化简化并改进了构建过程，并允许应用程序与 IDE 解耦，从而使您的发布周期更加轻松！

在开始本示例之前，我们将介绍一些关于 Gradle 的基本主题。

### 3.1.1 Gradle 插件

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

### 3.1.2 依赖管理

这是 Gradle 的一项关键功能，其主要目的是集中和自动化管理库依赖。人们认为依赖管理只是从远程源自动获取依赖，但此功能不仅仅如此，还包括自动获取依赖、检测传递依赖冲突等等。在本示例中，我们通过 DSL 声明依赖。

```
dependencies {
    compile 'com.google.gwt:gwt-user:2.7.0'
}
```

### 3.1.3 源代码集（Java 插件）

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

### 3.3.1 Gradle 安装

首先，下载 Gradle 2.3 版本并正确设置环境变量，具体如下：

