

## 6.5 使用 Gradle Wrapper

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

## 6.6 关键点

### 提示

- Gradle Wrapper 是标准化构建的良好实践
- 将 Gradle Wrapper 添加到版本控制系统中以分发给团队也是一种良好实践
- distributionUrl 属性可用于引用公司内网上的下载 URL 或自定义固定的 Gradle 版本。
- 如果通过 Gradle Wrapper 构建，PC 上安装的任何 Gradle 版本都将被忽略。
- 你将节省在每个开发者机器上安装和设置 Gradle 的时间。

## 6.7 下载 Eclipse 项目

这是 Gradle Wrapper 的示例。

### 下载

您可以在此处下载本示例的完整源代码：Gradle Wrapper 项目

## 第 7 章

### Gradle NetBeans 示例

在本示例中，我们将解释如何将 Gradle 与 NetBeans IDE 集成，以及如何执行基本的 Gradle 任务。

## 7.1 为什么在 NetBeans IDE 中使用 Gradle？

Gradle 是一个强大的构建和自动化工具。它具有许多优势，可实现跨平台和跨 IDE 的构建脚本开发。您应该可以毫无问题地将基于 Gradle 的应用程序迁移到不同的 IDE 或持续集成服务器。

## 7.2 要求

- NetBeans IDE 8.0.2
- JDK 1.7.0_67（或更高版本）
- Gradle 2.3（或更高版本）

## 7.3 在 NetBeans IDE 中安装 Gradle 插件

本文将执行的任务很简单。要在 NetBeans IDE 中安装 Gradle，请转到 工具 > 插件 > 可用插件。

然后，输入“Gradle”并选择作者为 Attila Kelemen 的“Gradle Support”插件，然后单击 安装。

![](img/84aa7bc24ae5892800693acb8ed5f008_65_0.png)

图 7.1：Gradle NetBeans 插件

## 7.4 如何在 NetBeans 中开始使用 Gradle？

我们将假设您已在计算机上安装 Gradle；如果尚未安装，请查看此处。

在此步骤中，我们需要为 Gradle 环境设置默认配置。

然后，转到 菜单 工具 > 选项 > 杂项 > Gradle。

在此处，我们需要在 Gradle 安装类别中设置 2 个重要且关键的配置。

![](img/84aa7bc24ae5892800693acb8ed5f008_66_0.png)

图 7.2：Gradle NetBeans 插件位置

首先，单击“更改”按钮通过提供本地文件夹来设置 Gradle 安装目录，然后进行另一项配置，设置 Gradle 用户主目录；如果您是 Windows 用户，则位于 C:\Users\%USER_NAME%.gradle 文件夹。

## 7.5 创建您的第一个 Gradle 项目

在 NetBeans IDE 中，我们需要设置一个根项目才能开始工作，因此打开新建项目向导，在 Gradle 类别中选择 Gradle 根项目，单击下一步，输入项目名称和 Maven 组 ID，然后单击 完成。

![](img/84aa7bc24ae5892800693acb8ed5f008_67_0.png)

图 7.3：Gradle 根项目

现在，我们需要向根项目添加子项目并使其运行，因此重复上一步，但不要选择根项目，请选择 Gradle 子项目。然后设置根项目的位置，如下所示：

![](img/84aa7bc24ae5892800693acb8ed5f008_68_0.png)

图 7.4：Gradle 子项目

在此步骤之后，我们需要在 common.gradle 脚本中将 sourceCompatibility 属性设置为 JDK 1.6、1.7 或 1.8 级别；对于本示例，我们将其更改为 1.7。调整属性后，确保两个项目（根项目和子项目）具有相同的配置，右键单击两个项目的名称，并将所有属性设置为 Java 编译级别 1.7。

![](img/84aa7bc24ae5892800693acb8ed5f008_69_0.png)

图 7.5：Gradle 项目属性

## 7.6 测试 Gradle 项目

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

## 7.7 关键点

### 提示

- Gradle NetBeans 插件目前仍是非官方的，但 Kelemen 已做出色工作。
- 在 NetBeans 中，Gradle 需要多项目结构，根项目是强制性的。
- 所有 Gradle 配置都需要在两个位置正确完成，以确保正常运行：Gradle 构建脚本和项目属性。

## 7.8 下载 NetBeans 项目

这是 Gradle NetBeans 插件的示例。

### 下载

您可以在此处下载本示例的完整源代码：Gradle NetBeans 项目

## 第 8 章

### Gradle War 插件（& Tomcat）示例

在本示例中，我们将学习如何使用 Gradle War 插件和 Gradle Tomcat 插件打包 WAR 文件并将其部署到 Tomcat 服务器。

## 8.1 Gradle War 插件简介

这是一个基本的 Gradle 插件，允许将 Web 应用程序打包为 WAR 文件。该插件为我们添加了一个 war 任务，我们可以调用它，而无需自己创建 war 任务。基本上，它是一个复制文件任务，在 WAR 文件中保持项目结构，但遵循某些配置。

- src/main/java 是 Java 源文件的默认目录。我们可以通过 source sets 自定义此目录。
- src/main/webapp 是 WAR 文件内容的默认 Web 资源目录。我们可以使用 webAppDirName 属性更改该值。
- 添加 2 个依赖项配置，providedCompile 和 providedRuntime，添加到这些配置中的任何依赖项都不会打包到 WAR 文件中，因此不会复制到 WEB-INF/lib 目录。通常，在这些依赖项配置中声明的库位于容器上。

## 8.2 开始所需内容？

- IDE：Eclipse Luna 4.4
- Java JDK 1.7
- Gradle 2.3 或更高版本，已安装并配置。

但主要思路是编辑 build.gradle 脚本，您可以只使用纯文本编辑器完成此操作，此外，您还应该有一个准备好进行开发的 Java Web 项目。

## 8.3 环境配置

请设置 Gradle 环境变量并在 IDE 上安装 Gradle 插件。为避免重复，请访问之前的文章，了解如何配置 Gradle 环境：Gradle Hello World 教程

