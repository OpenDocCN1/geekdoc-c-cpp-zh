

## 为 Jetty 配置 Web 扩展器

默认情况下，Web 扩展器假设你使用 Tomcat 来提供 Web 应用程序。但如果 Jetty 更合你的口味，那么你需要告诉 Web 扩展器将 Web 包部署到 Jetty 而不是 Tomcat。为 Jetty 配置 Web 扩展器的诀窍是安装一种称为片段（fragment）的特殊包。我们将在下一章中详细介绍片段，但目前只需知道，片段是一种用于向 OSGi 包添加额外内容的机制。

在这种情况下，片段需要两样东西：

- 其清单必须包含 Fragment-Host，且设置为 org.springframework.bundle.osgi.web.extender。这告诉 OSGi 框架，该片段将由 Web 扩展器包托管。

- META-INF/spring/extender 目录中必须存在一个 Spring 上下文定义文件，用于定义类型为 org.springframework.osgi.web.deployer.jetty.JettyWarDeployer 的 warDeployer Bean。这将覆盖 Web 扩展器使用的默认 TomcatWarDeployer。

我可以向你展示如何构建一个符合要求的片段。但如果你可以直接从 Spring-DM 仓库安装一个现成的片段，为什么还要费心自己构建呢？导入 Jetty Web 扩展器片段应该就能解决问题：

```
dwnjs% pax-import-bundle -g org.springframework.osgi \
? > -a jetty.web.extender.fragment.osgi -v 1.0.1
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwnjs (OSGi project)
task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] [pax:import-bundle] Importing Jetty Spring-DM Web Fragment (OSGi version) to
[INFO] com.dudewheresmyjar.dwnjs.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:48:30 CDT 2009
[INFO] Final Memory: 8M/16M
[INFO] ------------------------------------------------------------------------
dwnjs%
```

要让 Web 扩展器部署到 Jetty，你还需要设置一个包。在内部，Jetty WAR 部署器使用 CGLIB 来创建 Jetty 服务器的代理。该交互的细节并不重要，但重要的是我们要让 Jetty WAR 部署器可以使用 CGLIB。为此，我们将向混合中添加一个 CGLIB 包：

```
dmwj% pax-import-bundle -g org.springframework.osgi -a cglib-nodep.osgi \
? > -v 2.1.3-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing cglib no dependencies (OSGi version) to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:49:53 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ---------------------------------------------------
dmwj%
```

现在我们已经为 Web 包设置了应用程序所需的所有基础设施，是时候创建 Web 包本身了。

## 7.3 开发 Web 包

如我之前所述，Web 包是一种奇特的品种。在很多方面，它们类似于传统的 WAR 文件，但还包含一个 OSGi 就绪的清单，以便在 OSGi 框架中部署。但是，虽然向 WAR 文件添加清单可能使其成为 OSGi 包，但仅此还不足以充分利用 OSGi 的优势。

典型的 WAR 文件不仅包含应用程序的 Web 部分，还包含应用程序的完整功能。即使应用程序以模块化方式开发，这些模块最终也会作为 JAR 文件位于 WAR 的 WEB-INF/lib 目录中，如下一页的图 7.1 所示。

另一方面，OSGi Web 包不需要携带比应用程序 Web 部分更多的内容。应用程序的其余功能包含在单独的包中，如下一页的图 7.2 所示。Web 包从其他包中消费服务。

![](img/1e753e1355d8d3dca5fccacb660e00a3_142_0.png)

图 7.1：在传统的 Java Web 应用程序中，应用程序的所有模块最终都被打包在一个 WAR 文件中。

![](img/1e753e1355d8d3dca5fccacb660e00a3_142_1.png)

图 7.2：OSGi Web 包类似于 WAR 文件，但与其他包协作，而不是携带其自身的依赖项。

我们将使用 Spring 的 Web MVC 框架为我们的应用程序开发 Web 前端。这是一个相当轻量级的框架，并且与 Spring 自然集成。尽管如此，我们创建 Web 包所做的大部分工作也适用于几乎任何 Java Web 框架。

让我们从设置一个新的包项目开始。

### 设置 Web 包项目

创建 Web 包的第一步与创建任何其他包的第一步相同。我们必须创建包项目。因此，从 Dude 项目的顶级目录中，我们将再次使用 pax-create-bundle 来设置一个骨架包项目。

```
dwnjs% pax-create-bundle -p dwmj.web -n web -g com.dudewheresmyjar \
? > -v 1.0.0-SNAPSHOT -- -Dspring
[INFO] Scanning for projects...
...
[INFO] ------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:55:50 CDT 2009
[INFO] Final Memory: 10M/18M
[INFO] ------------------------------------------------------
dwmjs%
```

你会注意到，这次我与之前稍有不同。
除了标准的组 ID、工件 ID 和版本信息外，我还通过在命令行中包含 -Dspring 指定该项目是一个 Spring-DM 项目。第一个两个破折号表示后面跟的是 Maven 选项。-Dspring 选项告诉 Pax Construct Maven 插件在 META-INF/spring 目录中包含 Spring 上下文配置文件。

和之前一样，pax-create-bundle 在项目中放置了一些示例类。我们不需要这些类，所以将删除它们以便腾出空间：

```
dwmjs% cd web
web% rm src/main/java/dwmj/web/ExampleBean.java
web% rm src/main/java/dwmj/web/internal/ExampleBeanImpl.java
web%
```

但是，我们需要的是 Web 包将依赖的包。我们已经知道，应用程序的 Web 部分将使用索引服务来搜索 JAR 文件。因此，让我们导入索引包：

```
web% pax-import-bundle -g com.dudewheresmyjar -a index -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
...
[INFO] ------------------------------------------------------
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
[INFO] ------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.index [dwmj.index] as dependency to
[INFO] com.dudewheresmyjar.web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:57:29 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------
web%
```

Web 包还将处理 JarFile 实例，因此我们需要导入域包：

```
web% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwmj.domain] as dependency to
com.dudewheresmyjar:web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:58:00 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------------------------
web%
```

由于我们将使用 Spring MVC Web 框架，我们还需要将其添加到混合中：

```
web% pax-import-bundle -g org.springframework -a spring-webmvc -v 2.5.6
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding Spring Framework: Web MVC as dependency to
com.dudewheresmyjar:web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 21:23:45 CDT 2009
[INFO] Final Memory: 8M/19M
[INFO] ------------------------------------------------------------------------
web%
```

最后，就像我们从蜘蛛包中学到的那样，JarFile 类带有对 Compass 注解的传递依赖。这意味着我们将需要 Compass 包。

