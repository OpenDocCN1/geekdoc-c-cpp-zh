

将我们的仓库与控制器集成。这样，每当我们关闭 Web 服务器时，GetOrganized 就会记住所有待办事项。告别静态列表！

## 第 9 章
将仓库与控制器集成

在上一章中，我们构建了第一个仓库来访问和修改数据库。不过，仓库本身无法发挥作用，除非将其与 MVC 关联起来。这意味着要让仓库与控制器协同工作。对于 GetOrganized，我们将使用 TodoController，让它直接从 TodoRepository 检索信息。这将最终让我们摆脱静态列表 Todo.ThingsToBeDone。

为此，我们将使用一个名为 Castle Windsor 容器的开源产品，它将帮助创建带有各自仓库的控制器。这将使我们处于一个良好的位置，开始通过模拟仓库来对控制器进行测试驱动开发。

一旦我们将仓库与控制器集成，就可以简化验证模型的方式。我们将把 NHibernate 的内置验证框架应用到 MVC 模型中。这使得验证更易于阅读和实现。

最后，我们将了解 NHProfiler，这是一个商业的 NHibernate 性能分析器，可以帮助你轻松识别使用 NHibernate 时的性能问题。了解像 NHProfiler 这样的分析器的基础知识是有价值的，有助于尽早发现性能问题。

本章中的一些代码改编自开源项目 Sharp-Architecture。Sharp-Architecture 为 ASP.NET MVC 应用程序提供了高度可测试的架构。在这里，它帮助设置了 NHibernate 会话并处理了数据库事务。

将 NHibernate 集成到 MVC 中需要做的第一件事是启动 NHibernate 会话。

### 9.1 修复 MVC 内部的 NHibernate 会话

为了让 NHibernate 与 MVC 协同工作，我们需要一个地方来存储 NHibernate ISession。为此，我们将在 Web 项目的 Persistence 文件夹中创建一个名为 NHibernateSessionStorage 的类，位于 NHibernateConfiguration 类旁边。它将负责在每个进入的 Web 请求的 HttpContext 中检索和打开 NHibernate ISession。

```
public class NHibernateSessionStorage
{
    private const string CURRENT_SESSION_KEY =
        "nhibernate.current_session";

    public static ISession RetrieveSession()
    {
        HttpContext context = HttpContext.Current;
        if (!context.Items.Contains(CURRENT_SESSION_KEY))
            var session = context.Items[CURRENT_SESSION_KEY] as ISession;
        return session;
    }

    private static void OpenCurrent()
    {
        ISession session = NHibernateConfiguration.CreateAndOpenSession();
        HttpContext context = HttpContext.Current;
        context.Items[CURRENT_SESSION_KEY] = session;
    }

    public static void DisposeCurrent()
    {
        if (!HttpContext.Current.Items.Contains(CURRENT_SESSION_KEY))
            return;
        ISession session = RetrieveSession();
        if (session != null && session.IsOpen)
            session.Close();
        HttpContext context = HttpContext.Current;
        context.Items.Remove(CURRENT_SESSION_KEY);
    }
}
```

公共方法 RetrieveSession() 返回一个 NHibernate ISession。在第 8 行，我们获取当前的 HttpContext，它被用作存储设备。然后我们检查在键 CURRENT_SESSION_KEY 下的项集合中是否存在一个 ISession。这使得方法 RetrieveSession() 可以安全地多次调用，要么在第 14 行打开一个新的 ISession，要么返回已经为当前 Web 请求打开的那个 ISession。如果请求没有 ISession，则会调用 OpenSession() 并请求 NHibernateConfiguration 创建一个新的 ISession。然后它将 ISession 存回 HttpContext 中。

另一个公共方法 DisposeCurrent() 从 HttpContext 中关闭并释放 NHibernate ISession。在第 24 行，我们确保 HttpContext 中存在一个 ISession，因为只有使用 NHibernate 的请求才会有一个。如果没有 ISession，则我们不想调用 RetrieveSession()，因为那会打开一个新的 ISession。

现在我们将让 NHibernateSessionStorage 和 NHibernateConfiguration 发挥作用。我们需要修改 Global.asax.cs 来初始化 NHibernate，并确保每个 Web 请求都有一个 ISession。此外，Global.asax.cs 还负责在 Web 请求完成后安全地释放 NHibernate ISession。

```
public class MvcApplication : HttpApplication
{
    private readonly object lockObject = new object();
    private bool wasNHibernateInitialized;

    private void Application_BeginRequest(object sender, EventArgs e)
    {
        InitializeNHibernate();
    }

    private void Application_EndRequest(object sender, EventArgs e)
    {
        NHibernateSessionStorage.DisposeCurrent();
    }

    private void InitializeNHibernate()
    {
        if (!wasNHibernateInitialized)
        {
            lock (lockObject)
            {
                if (!wasNHibernateInitialized)
                {
                    NHibernateConfiguration.Init(
                        MsSqlConfiguration.MsSql2005.
                        ConnectionString(builder => builder.
                            FromConnectionStringWithKey("ApplicationServices")),
                        UpdateDatabase());
                    wasNHibernateInitialized = true;
                }
            }
        }
    }
}
}
}
}
private Action<Configuration> UpdateDatabase()
{
    return config => new SchemaUpdate(config).Execute(false, true);
}
}
```

每个进入 MVC 的 Web 请求都会触发方法 Application_BeginRequest()。或者，你可以创建一个运行相同代码的 HttpModule，并在 Web.config 中将其连接起来。这里我们将直接在 Global.asax.cs 中修改 ASP.NET 生命周期事件，以便于阅读。

Application_BeginRequest() 检查 NHibernate 是否已初始化。它永远不会像你可能预期的那样调用 RetrieveSession()。这是因为有些控制器可能不需要数据库连接，因此永远不会使用会话。相反，只有当仓库需要会话时才会检索 ISession。这将在稍后的第 9.2 节“在 Castle Windsor 中使用工厂方法检索会话”中介绍，第 196 页。

私有方法 InitializeNHibernate() 以线程安全的方式调用 NHibernateConfiguration。它使用两个私有成员 lockObject 和 wasNHibernateInitialized 来确保线程安全。在第 18 行，我们快速检查 NHibernate 是否已经初始化，因为我们只想执行一次。接下来在第 20 行，我们使用关键字 lock 指示程序对 lockObject 获取独占锁。这可以防止任何其他线程（传入的 Web 请求）在当前线程执行期间运行此代码的其余部分。为了更加安全，我们将在第 22 行对 wasNHibernateInitialized 进行第二次检查，以确保在我们获取锁之前的几毫秒内，另一个线程没有已经初始化 NHibernate。

一旦确定了初始化 NHibernate 的第一个线程，我们就调用 NHibernateConfiguration 来完成这项工作。我们在第 27 行将 Web.Config 中的连接字符串传递给它。这是我们在第 5.2 节“为成员提供程序设置 SQL Server”中设置的同一连接字符串，第 101 页。此外，在第 28 行通过调用 Execute(bool generateSQLScript, bool performUpgradeOnDatabase) 将数据库架构设置为升级。

正如我们希望确保每个 Web 请求只创建一个 NHibernate 会话一样，我们也希望在请求完成后安全地释放它们。方法 Application_EndRequest() 由 ASP.NET 在请求完成后调用。在这里，我们调用 NHibernateSessionStorage 的 DisposeCurrent() 方法来清理此资源。

这就是每个请求拥有一个 NHibernate ISession 所需的全部设置。我们现在可以继续使用控制反转（IoC）容器来初始化我们的仓库和 ISession 了。

### 9.2 使用 IControllerFactory 实现控制反转

随着 Web 应用程序变得越来越大和复杂，代码重复往往会增多。当你有一个开发人员团队，而他们对如何做某事（例如创建仓库）的看法不一致时，就会发生这种情况。例如，创建新仓库最简单的方法是直接调用 new 关键字。最简单的方法并不总是最聪明的。过一段时间，你会发现自己一遍又一遍地重复这一行代码。

避免这种重复的一种方法是创建一个 RepositoryFactory 类。工厂会为你提供一个已配置并可直接使用的特定仓库。现在，特定仓库的所有配置都在一个地方。因此，RepositoryFactory 有助于减少重复，并允许团队中的开发人员以一致的方式创建对象。然而，它们确实有一个缺点。如果仓库开始对其他对象有自己的依赖，那么你最终会让 RepositoryFactory 变得比需要的更复杂。

幸运的是，使用控制反转容器可以解决这些依赖和对象创建的麻烦。IoC 容器管理并解决对象之间的依赖关系。它们还集中化对象创建，类似于 RepositoryFactory，只不过它们为应用程序中的所有对象类执行此操作。

对于我们的 IoC 容器，我们将使用开源的 Castle Windsor 容器。.NET 空间中有许多 IoC 容器，除了

