

## Application concepts

- ASP.NET *应用程序* 是 Web 服务器上单个目录内的页面、代码和其他文件的集合。在大多数情况下，ASP.NET 应用程序对应于单个 Visual Studio Web 项目。

- 当第一个用户请求属于该应用程序的页面时，应用程序便开始。随后，ASP.NET 在处理页面请求之前初始化应用程序。

- 作为初始化的一部分，ASP.NET 从 HttpApplication 类创建一个 *应用程序对象*，从 HttpApplicationState 类创建一个 *应用程序状态对象*，并从 Cache 类创建一个 *缓存对象*。这些对象在应用程序的整个生命周期内存在，存储在应用程序状态或缓存中的项目可供应用程序的所有用户使用。

- 一旦应用程序启动，通常在 Web 服务器关闭之前不会结束。但是，如果你重新生成应用程序或编辑 Web.config 文件，则在用户下次请求属于该应用程序的页面时，应用程序将重新启动。

## Cache concepts

- 存储在缓存对象中的项目不一定会一直保留在服务器内存中，直到应用程序结束。可以为其设置过期日期，并且当内存不足时，服务器可以 *回收* 它们以释放内存。

- 由于缓存的工作方式，你可以在缓存中存储更大量的数据。但是，在使用之前，你始终需要检查数据是否仍然存在。

- 缓存对象通常用于存储更改不频繁的数据，例如州或国家列表。以这种方式在缓存中存储数据可以通过减少从数据库或其他数据存储中检索数据的次数来提高性能。

- ASP.NET 中的缓存可以通过输出缓存以声明方式完成，缓存项目可以通过依赖项自动删除，但这超出了本书的范围。缓存也可以由数据源服务器控件使用。

## Application state concepts

- 存储在应用程序状态对象中的项目将保留在服务器内存中，直到被明确删除或应用程序结束。由于这可能会给服务器带来压力，应谨慎使用应用程序状态。

- 应用程序状态最适合存储在应用程序执行过程中会更改的少量数据，例如请求应用程序的用户数量。

- 为确保应用程序对象不会同时被多个用户访问，应在更新时锁定它，并在更新完成时解锁。

## How to work with application state and cache data

图 8-7 介绍了使用应用程序状态和缓存数据的详细信息。此图中的第一个表显示两个类共有的成员，而第二个和第三个表显示特定于 Cache 和 HttpApplicationState 类的一些方法。

如你从表格下方的示例中所见，用于向应用程序状态和缓存中添加项目以及从中检索项目的技术，与用于处理会话状态中项目的技术相似。主要区别在于，你使用页面的 Application 或 Cache 属性从代码隐藏文件访问这些对象，并使用当前请求的 HttpContext 对象的 Application 或 Cache 属性从非代码隐藏文件的类访问这些对象。

但是，如果你要为添加到缓存中的项目设置过期时间，则需要使用 Cache 对象的 Insert 方法。Insert 方法是一个重载方法，但你最常用于设置过期时间的方法显示在此图的第二个表中。此方法有五个参数。

第一个和第二个参数是要存储的对象的名称和值，这与 Add 方法相同。第三个参数是一个 CacheDependency 对象。虽然此处未进行说明，但缓存依赖项允许在与缓存项目关联的内容发生更改时自动从缓存中删除该项目。例如，如果缓存的项目与数据库中的某个项目关联，则当数据库中的项目更改时，可以删除缓存的项目。不过，大多数情况下，你将为该参数输入 null 值。

第四个和第五个参数确定缓存项目的过期时间。第四个参数设置绝对过期时间，例如从现在起 20 分钟后，而第五个参数设置滑动过期时间，例如从上次访问该项目起 20 分钟后。如果你尝试为这两个参数都设置值，将会出错。相反，你必须只设置其中一个，然后使用 System.Web.Caching.Cache 枚举为另一个设置 NoAbsoluteExpiration 或 NoSlidingExpiration 值，如本图最后一个示例所示。

## Common members of the HttpApplicationState and Cache classes

| Indexer | Description |
|---|---|
| [name] | 指定名称的项目的值。如果你设置不存在的项目的值，则会创建该项目。 |
| Property | Description |
| Count | 集合中的项目数。 |
| Method | Description |
| Add(name, value) | 向集合中添加一个项目。 |
| Remove(name) | 从集合中删除指定名称的项目。 |

## The Insert method of the Cache class

| Method | Description |
|---|---|
| Insert(name, value, dependency, absolute, sliding) | 使用 CacheDependency 对象（可以为 null）以及绝对过期时间（例如从现在起 20 分钟）或滑动过期时间（例如从上次使用起 20 分钟）向缓存集合中添加一个项目。对过期时间使用 System.Web.Caching.Cache 枚举。 |

## Common methods of the HttpApplicationState class

| Method | Description |
|---|---|
| Clear() | 从应用程序状态集合中删除所有项目。 |
| Lock() | 锁定应用程序状态集合，以便只有当前用户可以访问它。 |
| Unlock() | 解锁应用程序状态集合，以便其他用户可以访问它。 |

## Two statements that add items to application state and cache

```
Application.Add("ClickCount", 0);
Cache.Add("states", states);
```

## Two statements that retrieve an item from application state and cache

```
int applicationCount = Convert.ToInt32(Application["ClickCount"]);
List<string> states = (List<string>)Cache["states"];
```

## Two statements that retrieve an item from a non-page class

```
int applicationCount =
Convert.ToInt32(HttpContext.Current.Application["ClickCount"]);
List<string> states = (List<string>)HttpContext.Current.Cache["states"];
```

## A statement that adds an item to cache with an absolute expiration time

```
Cache.Insert("states", states, null, DateTime.Now.AddMinutes(20),
System.Web.Caching.Cache.NoSlidingExpiration);
```

## How to work with application events

除了提供存储之外，应用程序对象还引发多个事件，你可以使用这些事件在应用程序生命周期的各个点运行代码，例如在应用程序启动、结束或发生错误时。这些事件的一个用途是初始化应用程序状态项目的值，如图 8-8 所示。要使用这些事件，你首先使用此图中描述的技术之一将 Global.asax 文件添加到项目。

当你首次添加此文件时，它将包含一个或多个事件处理程序的声明，具体取决于你用来添加它的技术。然后，你可以向这些事件处理程序中的任何一个添加代码，并可以添加其他事件处理程序。此图总结了你最可能使用的四个事件。

此图中的示例展示了如何初始化和更新名为 HitCount 的会话状态项目，该项目跟踪应用程序启动新会话的次数。在此示例中，Application_Start 事件处理程序从数据库中检索当前命中次数，并将名为 HitCount 的应用程序状态项目添加到应用程序状态对象。同样，Application_End 事件处理程序将 HitCount 项目保存到数据库，以便在应用程序下次启动时检索它时保持准确。虽然此处未显示包含用于检索和更新计数的方法的 HalloweenDB 类，但你只需要知道：GetHitCount 方法从数据库中以整数值检索当前命中次数，而 UpdateHitCount 方法将整数值保存到数据库。

HitCount 项目的更新发生在 Session_Start 事件处理程序中，该处理程序在每次新用户会话开始时引发。请注意，更新 HitCount 项目的代码使用了 Application 对象的 Lock 和 Unlock 方法。

使用应用程序状态数据时，在修改其任何数据时都应锁定应用程序状态集合。为尽量减少应用程序状态对象被锁定的时间，应在 Lock 和 Unlock 方法之间尽可能少地进行处理。

如果在更新计数时不锁定应用程序状态集合，则两个或多个用户可能会同时访问该计数。为了说明这是一个问题，假设三个用户在计数值为 11 时同时访问该计数项目。然后，当每个用户递增计数时，它变为 12，并且这是每个用户存储在应用程序状态集合中的值。但是，在这种情况下，正确的计数应该是 14。

