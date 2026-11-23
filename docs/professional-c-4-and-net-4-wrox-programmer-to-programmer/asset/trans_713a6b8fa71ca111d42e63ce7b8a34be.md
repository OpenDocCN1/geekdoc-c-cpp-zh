

搜索结果中应包含的属性为 name、description、givenName 和 wWWHomePage：

```
searcher.PropertiesToLoad.Add("name");
searcher.PropertiesToLoad.Add("description");
searcher.PropertiesToLoad.Add("givenName");
searcher.PropertiesToLoad.Add("wWWHomePage");
```

你已准备好执行搜索。不过，结果还应进行排序。DirectorySearcher 具有 Sort 属性，你可以在其中设置 SortOption。SortOption 类构造函数的第一个参数定义用于排序的属性；第二个参数定义排序方向。SortDirection 枚举具有 Ascending 和 Descending 值。

要开始搜索，可以使用 FindOne() 方法查找第一个对象，或使用 FindAll()。FindOne() 返回一个简单的 SearchResult，而 FindAll() 返回一个 SearchResultCollection。此处应返回所有作者，因此使用 FindAll()：

```
searcher.Sort = new SortOption("givenName", SortDirection.Ascending);
SearchResultCollection results = searcher.FindAll();
```

使用 foreach 循环，访问 SearchResultCollection 中的每个 SearchResult。SearchRequest 表示搜索缓存中的单个对象。Properties 属性返回一个 ResultPropertyCollection，你可以在其中使用属性名称和索引器访问所有属性和值：

```
SearchResultCollection results = searcher.FindAll();
foreach (SearchResult result in results)
{
    ResultPropertyCollection props = result.Properties;
    foreach (string propName in props.PropertyNames)
    {
        Console.Write("{0}: ", propName);
        Console.WriteLine(props[propName][0]);
    }
    Console.WriteLine();
}
```

搜索后也可以获取完整对象：SearchResult 具有 GetDirectoryEntry() 方法，可返回找到对象的相应 DirectoryEntry。

生成的输出显示了所有 thinktecture 合作伙伴列表的开头，包含所选属性：

```
givenName: Christian
adspath: LDAP://magellan/CN=Christian Weyer,OU=thinktecture,DC=innovation,
DC=local
description: Author
name: Christian Weyer

givenName: Christian
adspath: LDAP://magellan/CN=Christian Nagel,OU=thinktecture,DC=innovation,
DC=local
description: Author
name: Christian Nagel

givenName: Dominic
adspath: LDAP://magellan/CN=Dominick Baier,OU=thinktecture,DC=innovation,
DC=local
description: Author
name: Dominic Baier

givenName: Ingo
adspath: LDAP://magellan/CN=Ingo Rammer,OU=thinktecture,DC=innovation,
description: Author
name: Ingo Rammer

givenName: Jörg
adspath: LDAP://magellan/CN=Jörg Neumann,OU=thinktecture,DC=innovation,
DC=local
description: Author
name: Jörg Neumann
```

## 搜索用户对象

在本节中，你将构建一个名为 UserSearch 的 WPF 应用程序。该应用程序很灵活，因为可以输入特定的域控制器、用户名和密码以访问 Active Directory；否则，将使用运行进程的用户。在此应用程序中，你使用 Active Directory 服务的架构来获取用户对象的属性。用户可以输入筛选字符串来搜索域中的所有用户对象。还可以设置应显示的用户对象属性。

### 用户界面

用户界面显示带编号的步骤，以指示如何使用该应用程序（参见图 52-10）：

![](img/70ec1e507fa16a933b9a183760a019c9_1682_0.png)

图 52-10

- 1. 可以输入用户名、密码和域控制器。所有这些信息均为可选。如果未输入域控制器，则连接使用无服务器绑定。如果缺少用户名，则使用当前用户的安全上下文。
- 2. 一个按钮允许将用户对象的所有属性名称动态加载到 listBoxProperties 列表框中。
- 3. 可以选择要显示的属性。列表框的 `SelectionMode` 设置为 `MultiSimple`。
- 4. 可以输入用于限制搜索的筛选器。此对话框中设置的默认值用于搜索所有用户对象：`(objectClass=user)`。
- 5. 现在可以开始搜索了。

### 获取架构命名上下文

此应用程序只有两个处理程序方法：一个用于加载属性的按钮方法，另一个用于在域中启动搜索。首先，你从架构中动态读取用户类的属性以在用户界面中显示。

在处理程序 `buttonLoadProperties_Click()` 方法中，`SetLogonInformation()` 从对话框读取用户名、密码和主机名，并将其存储在类的成员中。接下来，方法 `SetNamingContext()` 设置架构的 LDAP 名称和默认上下文的 LDAP 名称。此架构 LDAP 名称用于设置列表框中属性的调用：`SetUserProperties()`。

```csharp
private void OnLoadProperties(object sender, RoutedEventArgs e)
{
    try
    {
        SetLogonInformation();
        SetNamingContext();
        SetUserProperties(schemaNamingContext);
    }
    catch (Exception ex)
    {
        MessageBox.Show(String.Format("check your input! {0}", ex.Message));
    }
}
```

`code snippet UserSearch/MainWindow.xaml.cs`

在帮助器方法 `SetNamingContext()` 中，你使用目录树的根来获取服务器的属性。你只关心两个属性的值：`schemaNamingContext` 和 `defaultNamingContext`。

```csharp
private void SetNamingContext()
{
    using (var de = new DirectoryEntry())
    {
        string path = "LDAP://" + hostName + "rootDSE";
        de.Username = username;
        de.Password = password;
        de.AuthenticationType = AuthenticationTypes.Secure;
        schemaNamingContext = de.Properties["schemaNamingContext"][0].ToString();
        defaultNamingContext = de.Properties["defaultNamingContext"][0].ToString();
    }
}
```

### 获取用户类的属性名称

你拥有用于访问架构的 LDAP 名称。可以使用它来访问目录并读取属性。你关心的不仅是用户类的属性，还有用户基类的属性：Organizational-Person、Person 和 Top。在此程序中，基类名称是硬编码的。你也可以使用 subClassOf 属性动态读取基类。

GetSchemaProperties() 返回包含特定对象类型所有属性名称的 IEnumerable<string>。所有属性名称都添加到列表框中：

```csharp
private void SetUserProperties(string schemaNamingContext)
{
    var properties = from p in GetSchemaProperties(schemaNamingContext,
        "User").Concat(
        GetSchemaProperties(schemaNamingContext,
        "Organizational-Person")).Concat(
        GetSchemaProperties(schemaNamingContext, "Top"))
        orderby p
        select p;
    listBoxProperties.DataContext = properties;
}
```

`code snippet UserSearch/MainWindow.xaml.cs`

在 GetSchemaProperties() 中，你再次访问 Active Directory 服务。这次，不使用 rootDSE，而是使用你之前发现的架构的 LDAP 名称。属性 systemMayContain 包含类 objectType 中允许的所有属性的集合：

```csharp
public IEnumerable<string> GetSchemaProperties(string schemaNamingContext,
    string objectType)
{
    IEnumerable<string> data;
    using (var de = new DirectoryEntry())
    {
        de.Username = username;
        de.Password = password;
        de.Path = String.Format("LDAP://{0}/CN={1},{2}", hostname, objectType, schemaNamingContext);
        PropertyValueCollection values = de.Properties["systemMayContain"];
        data = from s in values.Cast<string>()
            orderby s
            select s;
    }
    return data;
}
```

应用程序中的步骤 2 已完成。ListBox 控件拥有用户对象的所有属性名称。

### 搜索用户对象

搜索按钮的处理程序仅调用帮助器方法 FillResult()：

```csharp
private void OnSearch(object sender, RoutedEventArgs e)
{
    try
    {
        FillResult();
    }
```

