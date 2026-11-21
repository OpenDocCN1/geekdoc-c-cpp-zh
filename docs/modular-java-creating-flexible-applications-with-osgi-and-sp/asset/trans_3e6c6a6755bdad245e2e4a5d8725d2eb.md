

## Pax Exam 与 Spring-DM 的测试支持对比

我应该提到，Pax Exam 并不是在 OSGi 框架内测试 OSGi bundle 的唯一方式。Spring-DM 也提供了 bundle 级别的测试支持，其概念与 Pax Exam 所提供的非常相似。

事实上，有人可能会认为 Spring-DM 的测试支持优于 Pax Exam，因为它利用 Spring 的自动装配消除了从 OSGi 服务注册表中查找服务的需要。

虽然将服务自动装配到测试中当然是一件好事，但 Spring-DM 的测试支持基于 JUnit 3，（依我看来）这使得使用起来相当别扭。Spring-DM 已计划在 2.0.0 版本中支持 JUnit 4（以及 TestNG）。但在此之前，我更倾向于使用 Pax Exam 的 JUnit 4 风格测试，而非 Spring-DM 的服务自动装配。

为了确保索引服务确实按我们预期的方式工作，我们应该在包含其协作对象的上下文中测试索引服务。更具体地说，我们应该在 OSGi 框架内，连同其依赖的其他 bundle 一起测试索引服务 bundle。简而言之，我们应该编写一个集成测试。

这时我们就将 Pax Exam 加入我们的 OSGi 工具箱了。Pax Exam 是一个基于 JUnit 的集成测试框架，能够在框架内对 OSGi bundle 进行测试。正如你很快就会看到的，Pax Exam 特别有趣的地方在于，它不是将 bundle 部署到框架中然后从外部观察它们，而是将 Pax Exam 测试用例与被测 bundle 一起部署到框架内。

正如我们很快就会看到的，Pax Exam 测试用例依赖于可直接部署的 bundle。因此，我们不能将测试添加到索引服务 bundle 项目中——在运行测试用例时，索引服务 bundle 尚未构建。相反，我们将创建一个独立项目来拥有 bundle 的测试。

## 设置测试项目

首先，让我们进行一些基本的项目设置，从项目目录结构开始。由于测试将作为 Maven 2 构建的一部分运行，我们需要设置基本的 Maven 2 项目结构来容纳测试：

```
dwn% mkdir -p bundle-tests/src/test/java
```

接下来，让我们创建 Maven pom.xml 文件：

下载 dwn/bundle-tests/pom.xml

```
<project xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
http://maven.apache.org/maven-v4_0_0.xsd"
xmlns="http://maven.apache.org/POM/4.0.0"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<parent>
<relativePath>../poms/compiled</relativePath>
<groupId>com.dudewheresmyjar.dude.build</groupId>
<artifactId>compiled-bundle-settings</artifactId>
<version>1.0.0-SNAPSHOT</version>
</parent>
<modelVersion>4.0.0</modelVersion>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>bundle-tests</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>jar</packaging>
<dependencies>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>index</artifactId>
<version>1.0.0-SNAPSHOT</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>domain</artifactId>
<version>1.0.0-SNAPSHOT</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar.dude</groupId>
<artifactId>org.compass-project.compass</artifactId>
<version>2.1.1-SNAPSHOT</version>
<scope>test</scope>
</dependency>
</dependencies>
</project>
```

此 pom.xml 文件的关键部分是依赖项。这里我包含了迄今为止创建的两个 bundle（因为测试将使用这些 bundle 中的类）以及 Compass bundle（因为测试与 Compass 之间会存在传递依赖）。

我们还需要添加 Pax Exam。这包括以下 Maven 依赖项：

```
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam-container-default</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam-junit</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam-junit-extender-impl</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.url</groupId>
<artifactId>pax-url-dir</artifactId>
<version>0.4.0</version>
<scope>test</scope>
</dependency>
</dependencies>

<repositories>
<repository>
<id>OPS4J</id>
<url>http://repository.ops4j.org/maven2/</url>
<snapshots>
<enabled>true</enabled>
</snapshots>
</repository>
</repositories>
```

## 测试 Bundle 上下文

现在基本项目结构已经设置好，我们准备好编写 bundle 测试 IndexServiceBundleTest 了：

下载 dwm/bundle-test/src/test/java/dwm/index/IndexServiceBundleTest.java

```
package dwm.index.test;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.ops4j.pax.exam.CoreOptions.equinox;
import static org.ops4j.pax.exam.CoreOptions.mavenBundle;
import static org.ops4j.pax.exam.CoreOptions.options;
import static org.ops4j.pax.exam.CoreOptions.provision;

import java.util.List;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.ops4j.pax.exam.Inject;
import org.ops4j.pax.exam.Option;
import org.ops4j.pax.exam.junit.JUnit4TestRunner;
import org.osgi.framework.BundleContext;
import org.osgi.util.tracker.ServiceTracker;

import dwm.domain.JarFile;
import dwm.index.IndexService;

@RunWith(JUnit4TestRunner.class)
public class IndexServiceBundleTest {
    @Inject
    private BundleContext bundleContext;

    // ...
}
```

Pax Exam 测试用例只是使用名为 JUnit4TestRunner 的特殊测试运行器的 JUnit 4 测试用例。该测试运行器旨在启动一个或多个 OSGi 框架实现，安装一组 bundle，然后将测试类本身包装在一个临时生成的 bundle 中，该 bundle 在 OSGi 框架内与被测 bundle 一起运行。

此测试类的第一个元素是一个带有 @Inject 注解的私有 BundleContext 变量。@Inject 注解告诉 Pax Exam 自动注入临时生成 bundle 的 BundleContext，以便我们可以在测试中使用它。

为了告诉 Pax Exam 如何设置 OSGi 框架和 bundle，我们必须创建一个返回 Options 数组的方法，并用 @Configuration 注解它。对于我们的测试用例，我们将在 Equinox 中运行测试，使用我们的 domain 和 index bundle。我们还需要安装包装后的 Compass bundle 和 Pax Logging。以下是设置测试用例的配置方法：

```
@Configuration
public static Option[] configuration() {
 return options(equinox(),
 mavenBundle().groupId("org.ops4j.pax.logging").
 artifactId("pax-logging-service"),
 mavenBundle().groupId("org.ops4j.pax.logging").artifactId("pax-logging-api"),
 mavenBundle().groupId("com.dudewheresmyjar").artifactId("domain"),
 mavenBundle().groupId("com.dudewheresmyjar").artifactId("index"),
 mavenBundle().groupId("com.dudewheresmyjar.dude").
 artifactId("org.compass-project.compass").version("2.1.1-SNAPSHOT")
 ));
}
```

Pax Exam 通过以 options() 方法开头的流式接口提供测试配置。该方法接受一个或多个配置项。

在此示例中，我们提供了两个这样的配置项：一次对 equinox() 的调用，以指示我们希望测试在最新受支持版本的 Equinox 中运行；以及一次对 provision() 的调用，以列出要安装的 bundle。作为 provision() 的参数，我们使用 mavenBundle()，它根据 Maven 的 group ID、artifact ID 和（可选）version 来标识要安装的 bundle。

此处未显示的是，我们也可以通过将 felix() 和/或 knopflerfish() 作为参数添加到 options() 中，在 Felix 或 Knopflerfish 中运行这些测试。例如：

```
@Configuration
public static Option[] configuration() {
 return options(equinox(), felix(), knopflerfish(), provision(
 ...
 ));
}
```

