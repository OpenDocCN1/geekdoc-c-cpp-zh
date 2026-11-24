

**绝对过期日期** 一个 DateTime 对象，表示要添加的项的绝对过期日期。当此时间到达时，该对象会自动从缓存中移除。不受绝对过期日期约束的项必须使用表示最远允许日期的 NoAbsoluteExpiration 常量。绝对过期日期在项被读取或写入后不会更改。

**滑动过期** 一个 TimeSpan 对象，表示要添加的项的相对过期周期。当将参数设置为非 null 值时，过期日期参数会自动设置为当前时间加上滑动周期。如果显式设置了滑动过期，则不能同时设置绝对过期日期。从用户角度来看，这些是互斥参数。如果在项的自然过期时间之前访问该项，滑动周期会自动续期。

**优先级** 从 CacheItemPriority 枚举中选取的一个值，表示项的优先级。其值范围从 Low 到 NotRemovable。默认优先级为 Normal。优先级决定项的重要性；优先级较低的项会先被移除。

**更新回调** 如果指定，表示 ASP.NET Cache 对象在项因过期或关联依赖项更改而即将从缓存中移除时回调的函数。如果项是以编程方式从缓存中移除，或由缓存自身回收，则不会调用该函数。此回调使用的委托类型是 CacheItemUpdateCallback。

**移除回调** 如果指定，表示 ASP.NET Cache 对象在项即将从缓存中移除时回调的函数。这样，无论出于何种原因，应用程序都可以在其自身的项从缓存中移除时收到通知。如第 17 章“ASP.NET 状态管理”中所述，当会话状态以 InProc 模式工作时，会使用移除回调函数来触发 Session_End 事件。此回调使用的委托类型是 CacheItemRemovedCallback。

向 ASP.NET Cache 对象添加新项基本有三种方式——Item 属性的 set 访问器、Add 方法和 Insert 方法。Item 属性仅允许指定键和值。Add 方法只有一个包含上述所有参数的签名。Insert 方法是所有选项中最灵活的一种，并提供以下重载：

```
public void Insert(String, Object);
public void Insert(String, Object, CacheDependency);
public void Insert(String, Object, CacheDependency, DateTime, TimeSpan);
public void Insert(String, Object, CacheDependency, DateTime, TimeSpan,
CacheItemUpdateCallback);
public void Insert(String, Object, CacheDependency, DateTime, TimeSpan,
CacheItemPriority, CacheItemRemovedCallback);
```

以下代码片段显示了使用 Item set 访问器时在底层执行的典型调用：

```
Insert(key, value, null, Cache.NoAbsoluteExpiration,
Cache.NoSlidingExpiration, CacheItemPriority.Normal, null);
```

如果使用 Add 方法插入一个与现有项键匹配的项，则不会引发异常，什么都不会发生，并且该方法返回 null。

## 从缓存中移除项

所有标记了过期策略或依赖项的项，在系统中发生使其失效的情况时，都会自动从缓存中移除。另一方面，若要以编程方式移除项，则需使用 Remove 方法。请注意，此方法会移除任何项，包括标记了最高优先级（NotRemovable）的项。

以下代码片段展示了如何调用 Remove 方法：

```
var oldValue = Cache.Remove("MyItem");
```

通常，该方法返回刚从缓存中移除的值。但是，如果找不到指定的键，则方法失败并返回 null，但永远不会引发异常。

当带有关联回调函数的项从缓存中移除时，会将 CacheItemRemovedReason 枚举中的一个值传递给该函数以说明操作原因。该枚举包括表 18-3 中列出的值。

| 原因 | 说明 |
|---|---|
| DependencyChanged | 因为关联依赖项更改而移除。 |
| Expired | 因为过期而移除。 |
| Removed | 使用 Remove 以编程方式从缓存中移除。请注意，如果通过 Insert 或 Item 属性替换现有项，也可能触发 Remove 事件。 |
| Underused | 由系统移除以释放内存。 |

如果被移除的项关联了回调，则该函数会在移除项后立即执行。

请注意，CacheItemUpdateReason 枚举仅包含表 18-3 中的前两项。然而，奇怪的是，枚举成员背后的实际数值并不匹配。

## 跟踪项依赖项

通过 Add 或 Insert 方法添加到缓存的项可以关联到文件和目录数组，以及现有缓存项、数据库表或外部事件数组。新项与其缓存依赖项之间的链接通过 CacheDependency 类的实例来维护。CacheDependency 对象可以表示单个文件或目录，也可以表示文件和目录数组。此外，它还可以表示缓存键数组——即缓存中存储的其他项的键——以及要监视的其他自定义依赖对象，例如数据库表或外部事件。

CacheDependency 类拥有相当长的构造函数列表，用于支持表 18-4 中列出的可能性。

| 构造函数 | 说明 |
| :--- | :--- |
| String | 文件路径——即指向文件的 URL 或目录名 |
| String[] | 文件路径数组 |
| String, DateTime | 从指定时间开始监视的文件路径 |
| String[], DateTime | 从指定时间开始监视的文件路径数组 |
| String[], String[] | 文件路径数组和缓存键数组 |
| String[], String[], CacheDependency | 文件路径数组、缓存键数组和单独的 CacheDependency 对象 |
| String[], String[], DateTime | 从指定时间开始监视的文件路径数组和缓存键数组 |
| String[], String[], CacheDependency, DateTime | 从指定时间开始监视的文件路径数组、缓存键数组和单独的 CacheDependency 类实例 |

监视对象中的任何变化都会使当前项失效。请注意，可以设置开始监视变化的时间。默认情况下，监视在项存储到缓存后立即开始。CacheDependency 对象可以依赖于同一类的另一个实例。在这种情况下，对单独对象控制的项检测到的任何更改都会导致依赖关系断开，并随后使当前项失效。

在以下代码片段中，项与文件的时间戳关联。其净效果是，对文件所做的任何影响时间戳的更改都会使项失效，该项随后将从缓存中移除。

```
var dependency = new CacheDependency(filename);
Cache.Insert(key, value, dependency);
```

请记住，CacheDependency 对象需要通过绝对文件系统路径来获取文件和目录名。

## 定义移除回调

项移除是一个独立于应用程序行为和控制的事件。项移除的难点在于，由于应用程序对所发生的情况一无所知，它会尝试稍后访问已移除的项，但只能得到一个 null 值。为解决此问题，你可以在尝试访问前检查项是否存在，或者，如果你认为需要及时了解移除情况，可以注册回调并在项失效时重新加载项。如果缓存的项仅表示跟踪文件或查询的内容，这种方法尤其有意义。

以下代码演示了如何读取 Web 服务器文件的内容，并使用名为 MyData 的键将其缓存。该项带有移除回调进行插入。如果移除原因是 DependencyChanged，回调会简单地重新读取并重新加载文件。

```
void Load_Click(Object sender, EventArgs e)
{
    AddFileContentsToCache("data.xml");
}

void AddFileContentsToCache(String fileName)
{
    var file = Server.MapPath(fileName);
    var reader = new StreamReader(file);
    var data = reader.ReadToEnd();
    reader.Close();

    CreateAndCacheItem(data, file);

    // Display the contents through the UI
    contents.Text = Cache["MyData"].ToString();
}

void CreateAndCacheItem(Object data, String file)
{
    var removal = new CacheItemRemovedCallback(ReloadItemRemoved);
    var dependency = new CacheDependency(file);
    Cache.Insert("MyData", data, dependency, Cache.NoAbsoluteExpiration,
        Cache.NoSlidingExpiration, CacheItemPriority.Normal, removal);
}

void ReloadItemRemoved(String key, Object value,
        CacheItemRemovedReason reason)
{
    if (reason == CacheItemRemovedReason.DependencyChanged)
    {
        // At this time, the item has been removed. We get fresh data and
        // re-insert the item
        if (key == "MyData")
            AddFileContentsToCache("data.xml");

        // This code runs asynchronously with respect to the application,
        // so as the dependency gets broken. To test it, add some
        // code here to trace the event
    }
}

