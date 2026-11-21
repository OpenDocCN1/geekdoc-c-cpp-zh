

OSGi Web Bundle 与其他 bundle 并无不同。我们仍然需要一个 web.xml 文件，还需要一个 Spring 上下文文件。不过，Web Bundle 与常规 WAR 文件不同，它还需要一个 MANIFEST.MF 文件才能成为 OSGi Bundle。此外，Spring 上下文还需要包含对它将使用的索引服务的 <reference> 引用。

## 配置 Web Bundle

与任何 Web 应用程序一样，我们需要通过创建 web.xml 文件来配置 Web Bundle。更具体地说，因为我们使用 Spring MVC，所以需要配置 ContextLoaderListener 和 DispatcherServlet：

```
<web-app xmlns="http://java.sun.com/xml/ns/j2ee"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
  http://java.sun.com/xml/ns/javaee/web-app_2_4.xsd"
  version="2.4">

<display-name>Dude Where's My Jar? Web Application</display-name>

<context-param>
  <param-name>contextClass</param-name>
  <param-value>
  org.springframework.osgi.web.context.support.OsgiBundleXmlWebApplicationContext
  </param-value>
</context-param>

<context-param>
  <param-name>contextConfigLocation</param-name>
  <param-value>/WEB-INF/dude-osgi.xml</param-value>
</context-param>

<listener>
  <listener-class>
  org.springframework.web.context.ContextLoaderListener
  </listener-class>
</listener>

<servlet>
  <servlet-name>dude</servlet-name>
  <servlet-class>
  org.springframework.web.servlet.DispatcherServlet
  </servlet-class>
  <init-param>
    <param-name>contextClass</param-name>
    <param-value>
    org.springframework.osgi.web.context.support.OsgiBundleXmlWebApplicationContext
    </param-value>
</init-param>
<load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
<servlet-name>dude</servlet-name>
<url-pattern>*.htm</url-pattern>
</servlet-mapping>
</web-app>
```

DispatcherServlet 是 Spring 的前端控制器，处理传入的 HTTP 请求，并将其指派给相应的控制器类进行处理。这里的 `<servlet-mapping>` 将其配置为响应任何以 .htm 结尾的请求。

启动 DispatcherServlet 时，它会从基于 servlet 名称（由 `<servlet-name>` 元素指定）的 XML 文件加载其 Spring 上下文。在此示例中，DispatcherServlet 将从 WEB-INF/dude-servlet.xml 加载其 Spring 上下文：

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:mvc="http://www.springframework.org/schema/mvc"
xsi:schemaLocation="http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
http://www.springframework.org/schema/context
http://www.springframework.org/schema/context/spring-context-2.5.xsd">
<bean class="org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping"/>
<bean id="viewResolver"
class="org.springframework.web.servlet.view.InternalResourceViewResolver">
<property name="prefix" value="/WEB-INF/jsp/" />
<property name="suffix" value=".jsp" />
</bean>
<context:component-scan base-package="dmwj.web" />
</beans>
```

此 Spring 配置声明了两个 `<bean>`。当 DispatcherServlet 接收到请求时，DefaultAnnotationHandlerMapping bean 会将使用 @RequestMapping 声明的 URL 模式映射到 SearchController 的方法。控制器处理完成后，DispatcherServlet 将使用 InternalResourceViewResolver 将控制器返回的逻辑视图名称映射到 /WEB-INF/jsp 目录中的 JSP 视图实现。

Spring 上下文命名空间中的 `<component-scan>` 元素完成了 Spring 配置文件。这个近乎神奇的元素被配置为扫描 `dmwj.web` 包，查找使用 `@Component`、`@Controller`、`@Aspect`、`@Repository` 或 `@Service` 注解的类，并自动将这些类注册为 Spring 上下文中的 bean。事实证明，`SearchController` 位于该包中并使用了 `@Controller` 注解——因此将创建一个 `SearchController` bean。

此外，`<component-scan>` 将安排 `SearchController` bean 的 `indexService` 属性自动装配 `IndexService` 的实现。这是因为 `IndexService` 属性使用了 `@Autowired` 注解。但是，将被注入到 `indexService` 属性的 `IndexService` bean 在哪里呢？

## 定义其他 Spring 配置

为了将 OSGi 特定的 Spring 配置与其他 bean 分开，我将对索引服务的引用放在了一个单独的 Spring 配置文件中。这就是 `ContextLoaderListener` 的用途。与仅从单个配置文件加载 Spring 应用程序上下文的 `DispatcherServlet` 不同，`ContextLoaderListener` 从一个或多个其他文件加载更多上下文配置。在此示例中，`contextConfigLocation` 上下文参数将 `/WEB-INF/dude-osgi.xml` 标识为包含其他 Spring 配置详细信息的文件：

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:osgi="http://www.springframework.org/schema/osgi"
 xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
 http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi.xsd">
 <osgi:reference id="indexService"
  interface="dmwj.index.IndexService" />
</beans>
```

这个 Spring 配置应该看起来有点熟悉，因为它与我们为 spider bundle 使用的 OSGi 配置文件并无太大区别。在这两种情况下，`<reference>` 元素都用于从 OSGi 服务注册表中查找索引服务，并将其作为 bean 添加到 Spring 中。因为被引用的服务实现了 `IndexService`，所以它会自动装配到 `SearchController` 的 `IndexService` 属性中。

## 完善 Web Bundle 的清单

我们几乎准备好再次运行应用程序并查看 Web Bundle 的运行情况了。但是，关于 bundle 的清单，还有几个悬而未决的问题需要解决：

- 与典型的 bundle 不同，Web Bundle 遵循 WAR 文件约定，将类路径根设置在 WEB-INF/classes 和 WEB-INF/lib。我们需要告知 OSGi 框架此事。
- 我们在非 Java 文件中使用了多个 Spring 类（例如 DispatcherServlet 和 DefaultAnnotationHandlerMapping）。BND 会自动为其在 Java 代码中找到的依赖项在清单中创建 Import-Package 条目。但是，我们需要帮助它处理仅在 web.xml 或 Spring 配置文件中使用的依赖项。
- 我们在 JSP 中还使用了 JSTL 标签库。我们还需要将这些包提供给我们的 bundle。
- 当 Web Bundle 安装在 Jetty 或 Tomcat 中时，它将获得一个基于 bundle 符号名称的上下文路径（应用程序 URL 中的路径）。我们最好给它一个更友好的上下文路径。也许可以简单地称为 dude。

以下 osgi.bnd 文件应该能处理上述所有问题：

```
# Use this file to add customized Bnd instructions for the bundle
#
Bundle-Classpath: .,WEB-INF/classes
Import-Package: *,\\
 org.springframework.osgi.web.context.support,\\
 org.springframework.web.servlet,\\
 org.springframework.web.servlet.handler,\\
 org.springframework.web.servlet.mvc,\\
 org.springframework.web.servlet.view,\\
 dwmj.domain,\\
 org.springframework.web.servlet.mvc.annotation,\\
 org.springframework.web.context
Require-Bundle: org.springframework.osgi.jstl.osgi
Web-ContextPath: dude
```

Bundle-Classpath 标头指定了相对于 bundle JAR 文件根目录、应包含在 bundle 类路径中的路径。默认情况下，Bundle-Classpath: 设置为 .，以指示类路径应为 bundle JAR 的根目录。在此，我还将其设置为包含 WEB-INF/classes，因为编译后的 SearchController 类将位于该目录。

