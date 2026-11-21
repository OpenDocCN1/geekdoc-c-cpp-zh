

```
/
├── com
│   └── pragprog
│       └── hello
│           └── service
│               ├── HelloService.class
│               └── impl
│                   ├── HelloPublisher.class
│                   └── HelloImpl.class
└── META-INF
    └── MANIFEST.MF
```

图 2.3: HelloWorld 服务包的结构

此包的清单与我们之前创建的清单没有显著不同，但有一个新标头需要注意。Export-Package 标头将一个或多个包的内容发布给其他包使用。在这里，我们导出了 com.pragprog.hello.service 包，以便我们的服务的消费者可以看到并使用 HelloService 接口。

关于 Export-Package 特别有趣的是它不导出的包。具体来说，我们不导出 com.pragprog.hello.service.impl 包。这是因为服务的实现（还有 HelloPublisher）是最好保密的实现细节。不导出它们，实际上相当于将它们声明为私有或未发布。这可以防止如果另一个包尝试直接使用 HelloImpl 而不是通过其接口而可能发生的不良耦合。

现在我们准备将所有内容编译并打包到 JAR 文件中。在图 2.3 中，我们可以看到捆绑 JAR 的结构。

最后，让我们在 Equinox 中安装它：

```
osgi> install file:target/hello-service-1.0.0.jar
Bundle id is 2
osgi> ss
```

框架已启动。

| id | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | 活动 | com.pragprog.HelloWorld_1.0.0 |
| 2 | 已安装 | com.pragprog.HelloWorldService_1.0.0 |

```
osgi>
```

服务包现已安装，与我们先前部署的第一个 Hello World 包并存。但在启动该包之前，该服务对我们毫无用处：

```
osgi> start 2
```

```
osgi> ss
```

框架已启动。

| id | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | 活动 | com.pragprog.HelloWorld_1.0.0 |
| 2 | 活动 | com.pragprog.HelloWorldService_1.0.0 |

```
osgi>
```

当服务包启动时，Equinox 将调用 HelloPublisher 中的 start() 方法，从而在服务注册表中发布该服务。为了证明服务已发布，我们可以发出 Equinox 的 bundle 命令：

```
osgi> bundle 2
file:target/hello-service-1.0.0-SNAPSHOT.jar [2]
Id=2, Status=ACTIVE
Data Roots:/Users/wallsc/osgi/configuration/org.eclipse.osgi/bundles/2/data
Registered Services
{com.pragprog.hello.service.HelloService}={service.id=21}
No services in use.
Exported packages
com.pragprog.hello.service; version="0.0.0"[exported]
Imported packages
org.osgi.framework; version="1.4.0"<System Bundle [0]>
No fragment bundles
Named Class space
com.pragprog.HelloWorldService; bundle-version="1.0.0"[provided]
No required bundles
```

```
osgi>
```

请注意，我们的服务位于“已注册服务”标题下。同样，请注意 com.pragprog.hello.service 位于“已导出包”标题下。

在继续之前，值得注意的是，尽管 HelloPublisher 大量使用 OSGi API 来发布服务，但 HelloImpl 和 HelloService 完全不依赖 OSGi。

此时，服务已部署，但没有人在使用它。我们最初的 _你好世界_ 包仍在容器中，但其激活器仍在打印硬编码的问候语。让我们通过为其提供一个客户端来让服务包发挥作用。

## 消费服务

与其创建一个新包来消费 hello 服务，不如回头看看我们先前创建的原始 HelloWorld 激活器，并将其修改为使用 HelloWorld 服务：

```
Download HelloConsumer/src/main/java/com/pragprog/HelloWorld.java

package com.pragprog.hello;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.framework.ServiceReference;

import com.pragprog.hello.HelloService;

public class HelloWorld implements BundleActivator {

    public void start(BundleContext context) throws Exception {
        HelloService helloService = getHelloService(context);
        System.out.println(helloService.getHelloMessage());
    }

    public void stop(BundleContext context) throws Exception {
        HelloService helloService = getHelloService(context);
        System.out.println(helloService.getGoodbyeMessage());
    }

    private HelloService getHelloService(BundleContext context) {
        ServiceReference ref = context.getServiceReference(HelloService.class
                .getName());

        HelloService helloService = (HelloService) context.getService(ref);
        return helloService;
    }
}
```

这个新的 HelloWorld 激活器比第一个更有趣一些。新的 start() 和 stop() 方法不再打印硬编码的问候语，而是使用从 getHelloService() 返回的 HelloService。getHelloService() 方法只是一个便捷方法，用于在 OSGi 服务注册表中查找服务。它通过使用服务的类

![](img/1e753e1355d8d3dca5fccacb660e00a3_41_0.png)

图 2.4: 新的面向服务的 HelloWorld 激活器依赖于一个服务（部署在单独的包中）来提供其问候语。

乍一看可能不明显，但 getHelloService() 方法相当天真。在 OSGi 中，随着包的安装、更新、启动、停止和卸载，服务可以随时出现和消失。如果服务的包未处于活动状态或未安装，BundleContext 的 getService() 将返回什么？事实证明，如果服务不可用，getHelloService() 将返回 null，而对 getHelloMessage() 和 getGoodbyeMessage() 的调用将以 NullPointerException 的方式精彩地失败。

目前，我们假设服务始终可用。我们将在第 5 章“OSGi 服务”（第 80 页）中探讨更优雅地处理缺失服务的一些策略。

剩下要做的唯一事情是修改清单以反映对 HelloWorld 激活器所做的更改。由于激活器现在使用 HelloService 接口，我们必须将其包添加到 Import-Package 标头中：

```
Download hello-consumer/src/main/resources/META-INF/MANIFEST.MF

Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorld
Bundle-Name: HelloWorld
Bundle-Version: 1.0.1
Bundle-Activator: com.pragprog.hello.HelloWorld
Import-Package: org.osgi.framework,
 org.osgi.util.tracker,
 com.pragprog.hello.service
```

除了导入服务的接口包之外，我还将 Bundle-Version 提升到了 1.0.1，只是为了表明这是一个与我们已安装的包略有不同的包。

所有部件现在都已就绪。要查看效果，首先编译并将包打包为 JAR，然后将其安装到 Equinox。假设新版本的 JAR 文件位于与之前相同的位置，我们可以发出 update 命令：

```
osgi> update 1
Goodbye World!
Bonjour!
```

当我们要求 Equinox 更新包时，会发生很多事情。它首先停止包——这就是我们看到“再见，世界！”消息的原因。然后它卸载旧包，并从原始位置重新安装新包。最后，它启动包，从而打印问候消息。而且，这一切都无需重启 Equinox！

您是否注意到问候消息现在是“Bonjour!”了？这证明激活器正在使用服务，而不仅仅是打印旧的硬编码“Hello World！”消息。如果您需要进一步证据证明包已更新，请通过发出 ss 命令来检查状态：

```
osgi> ss
Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | 活动 | com.pragprog.HelloWorld_1.0.1 |
| 2 | 活动 | com.pragprog.HelloWorldService_1.0.0 |
```

```
osgi>
```

需要注意的是，版本号现在是 1.0.1，而之前是 1.0.0。

为了证明激活器确实在使用服务，bundle 命令再次派上用场：

```
osgi> bundle 1
file:../hello/target/hello-activator-1.0.0.jar [1]
Id=1, Status=ACTIVE
 Data Root=/Users/wallsc/osgi/configuration/org.eclipse.osgi/bundles/1/data
No registered services.
Services in use:

