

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

## 3.7 运行示例

在 GWT 项目根目录（即存放 Gradle 构建脚本的位置）打开命令行 shell。

![](img/84aa7bc24ae5892800693acb8ed5f008_35_0.png)

图 3.8：Gradle GWT 控制台

运行此命令即可完成所有工作。`gradle JettyRunWar`

![](img/84aa7bc24ae5892800693acb8ed5f008_35_1.png)

图 3.9：Gradle GWT 构建与运行

如果打开部署的 URL https://localhost:8089/GradleGWTIntegrationExampleJCG/，请仔细查看应用程序的名称和端口。

![](img/84aa7bc24ae5892800693acb8ed5f008_36_0.png)

图 3.10：Gradle GWT 运行

## 3.8 关键点

### 提示

- 您必须区分 buildScript 块与 repositories 和 dependencies 块的区别，这些是配置项，我们用它们来设置外部库的类路径、URL 仓库以及与其他库的依赖关系。
- 使用 SourceSets 设置 Java 源代码的自定义目录。Gradle 搜索源代码的默认目录是 src/main/java。
- Steffen Schäfer 开发的 Gradle-Gwt-Plugin 依赖项，它提供了所有 GWT 编译 Gradle 任务，并简化了 Gradle GWT 集成。
- 如果要使 Eclipse 项目与 GPE 兼容，必须将 addGwtContainer 设置为 true 并更新 Eclipse 中的类路径设置，否则 Eclipse GWT 项目可能会出现一些错误。
- 当我们运行 compileGwt 任务时，生成的资源（cache, draftOut, extra, gen, out, work）将分配到 root_project/build/gwt/ 目录中。
- 所有库都下载到目录：'C:\Users\Andres\.gradle\caches\modules-2\files-2.1'，即您的 Gradle 主目录，{gradle_home}/caches/modules-x/files-x.x/
- 如果出现错误，请检查目录 {gradle_home}/daemon/2.3 中的日志并尝试修复它们。（需预先激活 Gradle Daemon）
- 有关更多信息，请参阅 Gradle GWT Plugin 文档此处
- 如需了解有关 Gradle 任务和基本插件的更多信息，请参阅文档此处

## 3.9 下载 Eclipse 项目

### 下载

您可以在此处下载本示例的完整源代码：Gradle GWT Integration Example

## 第 4 章

## Gradle SourceSets 示例

Gradle SourceSets 是 Gradle Java 插件的一个关键概念，用于定义 Java 源文件的结构。在本示例中，我们将了解如何使用此概念，通过 Gradle 属性对其进行自定义，创建新的 sourceSet，获取文档并将其组装到 JAR 中。

## 4.1 Gradle SourceSets 简介

### 4.1.1 什么是 Gradle SourceSet？

SourceSet 是一组 Java 源文件和其他资源文件的集合，这些文件被一起编译和组装以供执行。SourceSets 的主要思想是将对项目具有共同含义的文件分组，而无需将它们分离到另一个项目中。

## 4.2 我们需要什么？

- 作为 IDE：Eclipse Luna 4.4
- Eclipse Gradle 插件
- JDK 1.7_75 或更高版本
- Gradle 2.3

但主要思想是编辑一个 `build.gradle` 脚本，您可以使用纯文本编辑器完成此操作，还应准备好一个可用于工作的 Java 项目。

## 4.3 环境配置

请设置 Gradle 环境变量并在 IDE 中安装 Gradle 插件。为了避免样板代码，请访问之前的帖子，了解如何配置 Gradle 环境。Gradle Hello World 教程 & Gradle GWT 集成示例

## 4.4 创建 Gradle 项目

转到 Eclipse 向导，然后使用 Gradle 项目向导。

![](img/84aa7bc24ae5892800693acb8ed5f008_39_0.png)

图 4.1：Gradle SourceSet 项目向导

然后，请在示例项目中选择 Java API 和 Implementation，因为这对本示例最有用，但您可以使用任何其他项目。

![](img/84aa7bc24ae5892800693acb8ed5f008_40_0.png)

图 4.2：Gradle SourceSet 示例项目

## 4.5 生成的 Build.Gradle（新 SourceSet 定义）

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

