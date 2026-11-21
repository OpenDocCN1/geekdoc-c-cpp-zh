

![](img/1e753e1355d8d3dca5fccacb660e00a3_32_0.png)

图 2.1：HelloWorld 激活器在包启动时输出 "Hello World!"，在包停止时输出 "Goodbye World!"。

我们几乎准备好看到包在行动中了。但首先，我们必须创建包 JAR 文件。为此，编译 HelloWorld.java，然后创建一个具有下一页图 2.2 所示结构的 JAR 文件。由于我使用 Maven，可以使用 Maven 的 package 目标创建 JAR 文件：

```
hello1% mvn package
[INFO] Scanning for projects...
[INFO]
[INFO] Building Hello World - OSGi Activator
[INFO]    task-segment: [package]
[INFO] -------------------------------------------
[INFO]
...
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Tue Mar 03 00:19:56 CST 2009
[INFO] Final Memory: 7M/13M
[INFO] -------------------------------------------
hello1%
```

随本书提供的示例代码可以使用 Maven 2 构建为包 JAR 文件。

4. http://progprog.com/files/cwosg/source_code

## Joe 问道……我必须使用 Maven 吗？

OSGi 本身并没有什么强制要求使用 Maven。不过，我认为 Maven 的编译时依赖管理与 OSGi 的运行时依赖管理之间存在大量协同效应。因此，使用 Maven 构建 OSGi 包项目似乎非常自然。

如果你不是 Maven 专家，也请放心。要跟随本书中的示例进行操作，你不需要知道太多关于 Maven 的内容。我们将只使用以下少数几个 Maven 目标：

- test：编译所有 Java 代码并运行单元测试。
- package：编译并测试 Java 代码，然后将项目类和资源打包为 JAR 或 WAR 文件。
- install：与 package 相同，但还会将 JAR/WAR 安装到本地 Maven 仓库中。

如果你想了解更多关于 Maven 的信息，我建议阅读 Sonatype 的《Maven：权威指南》（Com08）。*

* http://www.sonatype.com/products/maven/documentation/book-defguide

```
/
|-- com
|   |-- pragprog
|   |   |-- hello
|   |   |   |-- HelloWorld.class
|   |-- META-INF
|   |   |-- MANIFEST.MF
```

图 2.2：Hello World 激活器包的结构

## 安装包

创建好 JAR 包后，我们现在准备启动一个 OSGi 容器并尝试使用它。贯穿全书，我将使用 Equinox。我主要出于个人偏好选择了 Equinox。此外，我们稍后将使用 OSGi 片段，而 Felix 目前尚不支持片段。5 即便如此，你也欢迎使用 Felix 或任何你想要的其他 OSGi 容器。

5. 有关 Felix 中片段状态的信息，请参见 Felix 问题跟踪系统中的 FELIX-29。

首先，让我们启动 Equinox。如前所述，你可以以控制台模式启动 Equinox，如下所示：

```
equinox% java -jar org.eclipse.osgi_3.4.0.v20080605-1900.jar -console
```

```
osgi>
```

接下来，从 Equinox 提示符处，我们将安装 Hello World 包：

```
osgi> install file:target/hello-activator-1.0.0.jar
Bundle id is 1
```

```
osgi> ss
```

Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | INSTALLED | com.pragprog.HelloWorld_1.0.0 |

```
osgi>
```

执行 ss 命令后，我们看到我们的包正处于 INSTALLED 状态，等待启动。那么，就不让它等待了。要启动它，请发出 start 命令：

```
osgi> start 1
Hello World!
```

```
osgi>
```

start 命令以包 ID 作为其参数。请注意，一旦我们启动了包，熟悉的 "Hello World!" 问候语就被打印出来了。不仅如此，我们的小包现在处于 ACTIVE 状态，再次发出 ss 命令即可证明：

```
osgi> ss
```

Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | ACTIVE | com.pragprog.HelloWorld_1.0.0 |

这很酷。但这只展示了我们包能做的一半。现在让我们停止包并看看会发生什么：

```
osgi> stop 1
Goodbye World!
```

如预期，停止包在屏幕上输出了“Goodbye World！”消息。如果我们再次发出 ss 命令，将看到其状态不再是 ACTIVE：

```
osgi> ss
```

Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | RESOLVED | com.pragprog.HelloWorld_1.0.0 |

看到包处于 RESOLVED 状态，你是否有点惊讶？也许你期望它回到 INSTALLED 状态。目前，不用太担心包的状态——只需知道包不再处于活动状态即可。我们将在稍后的第 4.3 节“跟踪包生命周期”（第 78 页）中更详细地探讨包生命周期。

我激动不已！我们刚刚构建了第一个 OSGi 包，将其部署到 OSGi 容器中，并看到了它的运行效果。如果你愿意，可以继续摆弄它。随意启动和停止它多少次都可以。但不要过分沉迷……Hello World 示例还有更多有趣的内容等着你。

## 2.3 Hello World 服务包

包可以做很多事情。它可以简单地充当库，为其他包提供类和接口供其使用。或者，如前面的示例所示，包可以包含一个激活器，在包启动和停止时执行某些操作。包还可以做的另一件事是发布服务，供其他包消费。为了说明，让我们将 Hello World 示例拆分为两部分：一个发布提供问候服务的包，以及另一个包含服务消费者并打印这些问候的包。

## 发布 Hello 服务

创建服务的第一步是决定其接口的样子。在 OSGi 中，服务的接口不仅定义了其他组件如何与服务交互，还定义了其他组件如何查找服务。对于我们的 Hello World 服务，我们需要两个方法：一个用于返回问候消息，另一个用于返回告别消息。以下接口应该可以：

```
package com.pragprog.hello.service;

public interface HelloService {
    String getHelloMessage();
    String getGoodbyeMessage();
}
```

现在我们编写服务实现类。为了使事情更有趣，以下服务实现带有国际风格：

```
package com.pragprog.hello.service.impl;

import com.pragprog.hello.service.HelloService;

public class HelloImpl implements HelloService {
    public String getHelloMessage() {
        return "Bonjour!";
    }

    public String getGoodbyeMessage() {
        return "Arrivederci!";
    }
}
```

请注意服务实现的包及其与接口包的不同之处。虽然两者可以位于同一个包中，但将它们分开是一种良好的做法。正如我们很快将看到的，将它们分开将使得可以在导出的接口下发布服务供其他包使用，同时对服务的消费者隐藏其实现。

在 OSGi 中，服务被发布到容器内的服务注册表中，并由其实现的接口标识。因此，我们需要一种方法将 HelloImpl 注册到服务注册表。为此，让我们创建 HelloPublisher：

```
Download hello-service/src/main/java/com/pragprog/hello/service/impl/HelloPublisher.java

package com.pragprog.hello.service.impl;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.framework.ServiceRegistration;

import com.pragprog.hello.service.HelloService;

public class HelloPublisher implements BundleActivator {
	private ServiceRegistration registration;

	public void start(BundleContext context) throws Exception {
		registration = context.registerService(HelloService.class.getName(),
						new HelloImpl(), null);
	}

	public void stop(BundleContext context) throws Exception {
		registration.unregister();
	}
}
```

HelloPublisher 是一个包激活器，与我们之前创建的 HelloWorld 激活器类似。不过，这个激活器使用给定的 BundleContext 将 HelloImpl 的一个实例注册为服务。它通过调用 BundleContext 的 registerService() 方法来实现，传递服务接口（作为调用接口的 class.getName() 方法返回的 String）、HelloImpl 的一个实例，以及一组与服务关联的服务属性（就我们的目的而言，可以为 null）。

我们需要创建的最后一件事是包的 META-INF/MANIFEST.MF 文件：

```
Download hello-service/src/main/resources/META-INF/MANIFEST.MF

Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorldService
Bundle-Name: HelloWorldService
Bundle-Version: 1.0.0
Bundle-Activator: com.pragprog.hello.service.impl.HelloPublisher
Import-Package: org.osgi.framework
Export-Package: com.pragprog.hello.service
```

