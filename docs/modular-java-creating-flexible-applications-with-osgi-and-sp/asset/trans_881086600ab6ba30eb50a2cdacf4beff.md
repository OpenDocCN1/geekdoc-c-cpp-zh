

## 如何不将 Spring 上下文发布为服务

如果你不希望某个 bundle 的 Spring 上下文被发布为服务，则需要通过 Spring-Context: 头部说明：Spring-Context: META-INF/spring/*.xml;publish-context:=false 通过将 publish-context 指令设置为 false，我们要求 Spring-DM 加载 META-INF/spring 中的 XML 文件来初始化 Spring 上下文，但不要将该上下文发布到 OSGi 服务注册表中。

一打接口，你可以使用其中任何一个来检索 bundle 的 Spring 上下文。

既然我们已经将 index bundle 转换为使用 Spring-DM，现在让我们把注意力转向 spider bundle，看看 Spring-DM 是否能帮助我们消除所有编写用于消费 index 服务的代码。

## 6.3 将服务注入消费者

还记得吗，消费服务比发布服务要复杂得多。服务消费者必须小心处理服务的传递性，以确保它不会尝试使用已经消失或已被新版本替换的服务。所有这些服务管理工作都导致 spider bundle 的激活器和 spider 实现类中出现了大量代码。

Spring-DM 能够消除我们 index bundle 中的 OSGi 特定代码。它能对 spider bundle 做同样的事吗？当然可以！事实上，你很快就会发现，使用 Spring-DM 消费服务与发布服务并无太大区别。

首先... 与 index bundle 一样，我们不再需要 spider bundle 的 bundle 激活器。那么，我们直接把它删掉：

```
dwmj% cd spider
spider% rm src/main/java/dwmj/spider/impl/SpiderActivator.java
```

别忘了也从 osgi.bnd 中移除 Bundle-Activator: 条目。

既然 spider 的 bundle 激活器已经不存在了，我们就不再有办法给 MavenSpider 提供一个服务追踪器来查找 index 服务。但这没关系，因为我们不是要给 MavenSpider 提供获取 index 服务的方式，而是要将 index 服务注入到 MavenSpider 中：

```
Download dwmj/spider/src/main/java/dwmj/spider/internal/MavenSpider.java

public class MavenSpider {
  private static final Logger LOGGER = Logger.getLogger("MavenSpider");
  private JarFilePopulator[] jarFilePopulators = new JarFilePopulator[0] {};
  private String repositoryUrl;
  private boolean active = true;
  private IndexService indexService;

  public MavenSpider(IndexService indexService) {
    this.indexService = indexService;
  }
}
```

我们用一个对 IndexService 的引用替换了 ServiceTracker。实际上，我们将向 MavenSpider 注入 index 服务的代理（它会自动处理服务的瞬态特性）。但就所有实际目的而言，你可以假装它就是真正的服务——MavenSpider 感知不到区别。

请注意，MavenSpider 不再实现 java.lang.Runnable。最初，我们必须在单独的线程中启动 MavenSpider，以免它阻塞 spider bundle 的启动。但现在 Spring 将启动 MavenSpider，因此它不再需要实现 Runnable。

为了让 MavenSpider 准备好使用 Spring-DM，我们还需要做一个小调整。既然我们正在将 IndexService 引用注入 MavenSpider，我们需要修改它，使其直接使用 IndexService，而不是尝试从 ServiceTracker 中查找它。以前，MavenSpider 中有一段类似这样的代码：

```
Download dwmj/spider/src/main/java/dwmj/spider/internal/MavenSpider.java

if (jarFile.isEnabled()) {
  IndexService indexService =
      (IndexService) IndexServiceTracker.getService();

  if(indexService != null) {
    indexService.addJarFile(jarFile);
  }
}
```

但既然 ServiceTracker 已不存在，这就简单多了：

```
if (jarFile.isIndexable()) {
  IndexService.addJarFile(jarFile);
}
```

太棒了！我们已经成功将 MavenSpider 转换为 POJO，消除了所有 OSGi API 的痕迹。为了完成 spider bundle 向 Spring-DM 的转换，我们需要将 MavenSpider 配置为 Spring bean，并向其注入对 index 服务的引用。首先，我们将配置对 index 服务的引用：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/osgi"
  xmlns:beans="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/osgi
  http://www.springframework.org/schema/osgi/spring-osgi.xsd
  http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

  <reference id="indexService"
    interface="dwmj.index.IndexService" />

</beans:beans>
```

<reference> 元素与 <service> 元素并无太大区别，只是方向相反。interface= 属性告诉 Spring 使用 dwmj.index.IndexService 接口从 OSGi 服务注册表中查找服务。id= 属性实际上是 <service> 元素 ref= 属性的另一面——但与引用另一个 Spring bean 不同，id= 属性为 index 服务代理提供一个名称，以便我们可以将其注入到 MavenSpider 中。

说到将 index 服务注入 MavenSpider，让我们来配置 spider bean：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

  <bean class="dwmj.spider.internal.MavenSpider"
    init-method="run" destroy-method="stop">
    <constructor-arg ref="indexService" />
    <property name="repositoryUrl" value="http://repo2.maven.org/maven2/" />
    <property name="jarFilePopulators">
      <list>
        <bean class="dwmj.spider.internal.PomBasedJarFilePopulator" />
        <bean class="dwmj.spider.internal.JarContentBasedJarFilePopulator" />
      </list>
    </property>
  </bean>
</beans>
```

第三个 <constructor-arg> 在构建 MavenSpider 时将名为 indexService 的 bean 注入其中。构建完成后，Spring 将通过调用 run() 方法启动 spider，如 <bean> 元素的 init-method= 属性所示。之后，当 Spring 上下文关闭（即 bundle 停止时），Spring 将调用 stop() 方法停止 spider，如 destroy-method= 属性所示。

spider bundle 现在已经从一个 Java 代码中到处都是 OSGi API 片段的 bundle，转变为一个包含由 Spring 管理的简单 POJO 的 bundle。在继续之前，还有一件事要做……让我们构建 spider bundle 并看看它是否能正常工作。首先，构建……

```
spider% mvn install
[INFO] Scanning for projects...
...
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 20 18:00:13 CDT 2009
[INFO] Final Memory: 14M/31M
[INFO] --------------------------------------------------------------
spider%
```

……然后进行部署：

```
spider% cd ..
dwmj% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
Framework is launched.
```

## Joe 问道...

### 如果服务不可用怎么办？

当我们使用 <reference> 元素来消费 index 服务时，我们假设该服务随时可用。但如果它不可用呢？

默认情况下，Spring-DM 会等待五分钟，直到服务可用，之后才会抛出未检查的 ServiceUnavailableException。如果你想更改超时时间，有两种选择。

首先，你可以在 <reference> 元素上设置 timeout= 属性，以按引用调整超时时间：

```xml
<reference id="indexService"
  interface="com.dudewheresmyjar.index.IndexService"
  timeout="60000"/>
```

或者，你可以通过在 XML 文件根元素上设置 osgi:default-timeout= 来更改默认超时值：

```xml
<beans xmlns="http://www.springframework.org/schema/osgi"
  xmlns:osgi="http://www.springframework.org/schema/osgi"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/osgi
  http://www.springframework.org/schema/osgi/spring-osgi.xsd
  http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans.xsd"
  osgi:default-timeout="60000">
  <reference id="indexService"
    interface="com.dudewheresmyjar.index.IndexService" />
</beans>
```

