

![](img/2f7f6d57daf7bad0a388e880ce82d059_103_0.png)

### 图 5.1: 为通知创建的 SQL 缓存表

基本上，当发生更改时，会在该表中写入一条记录。SQL Server 轮询会查询此表以获取更改。

![](img/2f7f6d57daf7bad0a388e880ce82d059_103_1.png)

### 图 5.2: 新建存储过程

## 由 aspnet_regsql 创建的新存储过程

简要说明存储过程的功能。

> “AspNet_SqlCacheRegisterTableStoredProcedure”：此存储过程将表设置为支持通知。该过程通过向表添加通知触发器来工作，当任何行被插入、删除或更新时，该触发器将触发。

> “AspNet_SqlCacheUnRegisterTableStoredProcedure”：此存储过程获取已注册的表并删除通知触发器，因此不会生成通知。

> "AspNet_SqlCacheUpdateChangeIdStoredProcedure"：通知触发器调用此存储过程来更新 AspNet_SqlCacheTablesForChangeNotification 表，从而指示表已更改。

> AspNet_SqlCacheQueryRegisteredTablesStoredProcedure：此过程仅从 AspNet_SqlCacheTablesForChangeNotification 表中提取表名。它用于快速查看所有已注册的表。

> AspNet_SqlCachePollingStoredProcedure：此过程将从 AspNet_SqlCacheTablesForChangeNotification 表中获取更改列表。它用于执行轮询。

## 为单个表启用通知

创建必要的存储过程和表后，我们需要指定哪些表需要启用通知。

- 可以通过两种方式实现：
- aspnet_regsql -et -E -d Northwind -t Products
- Exec AspNet_SqlCacheRegisterTableStoredProcedure 'TableName'

为通知注册表会在内部为表创建触发器。例如，对于 "products" 表，将创建以下触发器。因此，对 "Products" 表所做的任何修改都将更新 "AspNet_SqlCacheNotification" 表。

```
CREATE TRIGGER
dbo.[Products_AspNet_SqlCacheNotification_Trigger] ON
[Products]
FOR INSERT, UPDATE, DELETE
AS
BEGIN
SET NOCOUNT ON
EXEC dbo.AspNet_SqlCacheUpdateChangeIdStoredProcedure
N'Products'
END
```

"AspNet_SqlCacheTablesForChangeNotification" 包含您监视的每个表的一条记录。当您对表进行更改（例如插入、删除或更新记录）时，更改 ID 列将加 1。ASP.NET 会反复查询此表，以跟踪每个表的最近更改值。当此值在后续读取中发生变化时，ASP.NET 知道该表已更改。

![](img/2f7f6d57daf7bad0a388e880ce82d059_104_0.png)

显示 "AppUser" 表数据已更改

### 图 5.3: 缓存通知表中的条目

## 使用“web.config”文件启用 ASP.NET 轮询

现在，我们已在数据库端完成所有配置，以便在 ASP.NET 端使 SQL 缓存正常工作，我们需要在 web.config 文件中进行一些配置。

我们需要在“web.config”文件中设置两个属性：

- 将“Enabled”属性设置为 true 以启用缓存。
- 将轮询时间属性设置为每次轮询之间的毫秒数

以下是 web.config 文件的快照。

```
<configuration>
<connectionStrings>
<add name="Northwind"
connectionString="server=localhost;database=Northwind;UID=sa;PWD="/>
</connectionStrings>
<system.web>
<caching>
<sqlCacheDependency enabled="true" pollTime="1000" >
<databases>
<add name="Northwind" connectionStringName="Pubs" />
</databases>
</sqlCacheDependency>
</caching>
</system.web>
</configuration>
```

启用 CacheDependency 功能

每次轮询之间的毫秒数

### 图 5.4: SQL 缓存的 Web.config 文件修改

最后在 ASP.NET 代码中使用 Cache 依赖项对象

现在是使用缓存依赖项与编程数据缓存、数据源控件和输出缓存的最后一步。

对于编程数据缓存，我们需要创建一个新的 SqlCacheDependency 并将其提供给 Cache.Insert() 方法。在 SqlCacheDependency 构造函数中，您需要提供两个字符串。第一个是您在 web.config 文件的 section 中的 element 中定义的数据库名称，例如：Northwind。第二个是链接表的名称，例如：Products。

```
private static void CacheProductsList(List<ClsProductItem> products)
{SqlCacheDependency sqlDependency = new SqlCacheDependency("Northwind",
"Products");
HttpContext.Current.Cache.Insert("ProductsList", products, sqlDependency,
DateTime.Now.AddDays(1), Cache.NoSlidingExpiration);}
private static List<ClsProductItem> GetCachedProductList()
{return HttpContext.Current.Cache["ProductsList"] as
List<ClsProductItem>;}
```

ClsProductItem 是业务类，这里我们尝试缓存 ClsProductItem 列表，而不是 DataSet 或 DataTable。

以下方法由 ObjectDataSource 控件用于检索产品列表

```
public static List<ClsProductItem> GetProductsList(int catID, string sortBy)
{
//Try to Get Products List from the Cache
List<ClsProductItem> products = GetCachedProductList();
if (products == null)
{
//Products List not in the cache, so query the Database layer
ClsProductsDB db = new ClsProductsDB(_connectionString);
DbDataReader reader = null;
products = new List<ClsProductItem>(80);
if (catID > 0)
{
//Return Product List from the Data Layer
reader = db.GetProductsList(catID);
}
else
{
//Return Product List from the Data Layer
reader = db.GetProductsList();
}
//Create List of Products -List if ClsProductItem-
products = BuildProductsList(reader);
reader.Close();
//Add entry to products list in the Cache
CacheProductsList(products);
}
products.Sort(new ClsProductItemComparer(sortBy));
if (sortBy.Contains("DESC")) products.Reverse();
return products;
}
```

要对输出缓存执行相同的技巧，您只需设置 SqlDependency 属性，用冒号分隔数据库依赖项名称和表名：

```
<%@ OutputCache Duration="600" SqlDependency="Northwind:Products" VaryByParam="none" %>

```

相同的技术适用于 SqlDataSource 和 ObjectDataSource 控件：

```
<asp:SqlDataSource EnableCaching="True" SqlCacheDependency="Northwind:Products" ... />

```

> 注意：ObjectDataSource 不支持对自定义类型（如我们示例中的类型）进行内置缓存。它仅对 DataSets 和 DataTables 支持此功能。

只需运行 SQL Server 分析器进行示例检查，查看第一次运行后 SQL 是否实际访问了数据库。

## 什么是 Post Cache 替换？

当我们想要缓存整个页面，但又需要缓存页面中某些动态区域时，会使用 Post Cache 替换。每日名言、随机照片和 AdRotator 等示例都是可以实现 Post Cache 替换的场景。

Post-cache 替换可以通过两种方式实现：

- 调用新的 Response.WriteSubstitution 方法，将其传递给所需替换方法回调的引用。
- 在页面所需位置添加 <asp:Substitution> 控件，并将其 methodName 属性设置为回调方法的名称。

```
private static string GetDateToString(HttpContext context)
{
    return "<b>" + DateTime.Now.ToString() + "</b>";
}

```

![](img/2f7f6d57daf7bad0a388e880ce82d059_107_0.png)

```
protected void Page_Load(object sender, EventArgs e)
{
    Response.Write("This date is cached with the page: ");
    Response.Write(DateTime.Now.ToString() + "<br />");
    Response.Write("This date is now: ");
    Response.WriteSubstitution(new
    HttpResponseSubstitutionCallback(GetDateToString));
}

```

### 图 5.5: “WriteSubstitution” 在操作中

您可以看到，这里有一个名为“GetDateToString()”的静态函数。我们将响应替换回调传递给“WriteSubstitution”方法。因此，当 ASP.NET 页面框架检索

