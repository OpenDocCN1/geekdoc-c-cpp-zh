

## 默认命名上下文

如果路径中未指定可分辨名称，则绑定过程将针对默认命名上下文进行。您可以借助 rootDSE 读取默认命名上下文。LDAP 3.0 将 rootDSE 定义为目录服务器上目录树的根。例如：

```
LDAP://rootDSE
```

或

```
LDAP://servername/rootDSE
```

通过枚举 rootDSE 的所有属性，您可以获取有关 defaultNamingContext 的信息，该信息将在未指定名称时使用。schemaNamingContext 和 configurationNamingContext 指定用于访问 Active Directory 存储中的架构和配置所需的名称。

以下代码用于获取 rootDSE 的所有属性：

```
try
{
    using (var de = new DirectoryEntry())
    {
        de.Path = "LDAP://mgallem/rootDSE";
        de.UserName = @"cninnovation\\christian";
        de.Password = "#Pa$Word";
        PropertyCollection props = de.Properties;
        foreach (string prop in props.PropertyNames)
        {
            PropertyValueCollection values = props[prop];
            foreach (string val in values)
            {
                Console.WriteLine("{0}: *", prop);
                Console.WriteLine(val);
            }
        }
    }
}
catch (COMException ex)
{
    Console.WriteLine(ex.Message);
}
```

代码片段 DirectoryServicesSamples/Program.cs

> 要在您的机器上运行此代码，您必须更改要访问的对象的路径，包括服务器名称。

该程序显示默认命名上下文（defaultNamingContext DC=cninnovation, DC=local）、可用于访问架构的上下文（CN=Schema, CN=Configuration, DC=cninnovation, DC=local）以及配置的命名上下文（CN=Configuration, DC=cninnovation, DC=local），如下所示：

```
currentTime: 20090925113508.0Z
subschemaSubentry: CN=Aggregate, CN=Schema, CN=Configuration, DC=cninnovation,
DC=local
defaultNamingContext: CN=NTDS Settings, CN=MAGELLAN, CN=Servers,
CN=Default-First-Site-Name, CN=Sites, CN=Configuration, DC=cninnovation, DC=local
namingContexts: DC=cninnovation, DC=local
namingContexts: CN=Configuration,DC=cninnovation,DC=local
namingContexts: CN=Schema,CN=Configuration,DC=cninnovation,DC=local
namingContexts: DC=cninnovation,DC=local
namingContexts: DC=ForestDnsZones,DC=cninnovation,DC=local
namingContexts: DC=DomainDnsZones,DC=cninnovation,DC=local
defaultNamingContext: DC=cninnovation,DC=local
schemaNamingContext: CN=Schema,CN=Configuration,DC=cninnovation,DC=local
configurationNamingContext: CN=Configuration,DC=cninnovation,DC=local
rootDomainNamingContext: DC=cninnovation,DC=local
supportedControl: 1.2.840.113556.1.4.319
supportedControl: 1.2.840.113556.1.4.801
```

## 对象标识符

每个对象都有一个全局唯一标识符（GUID）。正如您可能已经从 COM 开发中了解到的，GUID 是一个唯一的 128 位数字。您可以使用 GUID 绑定到对象。这样，无论对象是否被移动到不同的容器，您总能获得同一个对象。GUID 在对象创建时生成，并且始终保持不变。

您可以通过 DirectoryEntry.NativeGuid 获取 GUID 字符串表示形式。然后，此字符串表示形式可用于绑定到对象。

此示例显示了用于绑定到由 GUID 表示的特定对象的无服务器绑定的路径名：

```
LDAP://<GUID=14abbd652ae1a47ab60782dcfc78ea>
```

## 用户名

如果必须使用其他用户来访问目录（可能当前用户没有访问 Active Directory 所需的权限），则必须为绑定过程指定明确的用户凭据。Active Directory 有多种指定用户名的方式。

## 旧版登录

使用旧版登录时，可以使用 Windows 2000 之前的域名指定用户名：

```
domain\username
```

## 可分辨名称

也可以通过用户对象的可分辨名称来指定用户，例如：

```
CN=Administrator, CN=Users, DC=thinktecture, DC=local
```

## 用户主体名称

对象的用户主体名称（UPN）由 userPrincipalName 属性定义。系统管理员使用 Active Directory 用户和计算机工具在用户属性的“账户”选项卡中通过登录信息指定此名称。请注意，这不是用户的电子邮件地址。

此信息也可唯一标识用户，并可用于登录：

```
Nagel@thinktecture.local
```

## 身份验证

对于安全的加密身份验证，还可以指定身份验证类型。可以通过 DirectoryEntry 类的 AuthenticationType 属性设置身份验证。可赋的值是 AuthenticationTypes 枚举值之一。由于该枚举使用 [Flags] 属性标记，因此可以指定多个值。一些可能的值包括：发送的数据经过加密的；ReadonlyServer，用于指定只需要只读访问权限；以及 Secure，用于安全身份验证。

## 使用 DirectoryEntry 类进行绑定

System.DirectoryServices.DirectoryEntry 类可用于指定所有绑定信息。您可以使用默认构造函数，并通过 Path、UserName、Password 和 AuthenticationType 属性定义绑定信息，或者在构造函数中传递所有信息：

```
var de = new DirectoryEntry();
de.Path = "LDAP://platinum.DC=thinkture.DC=local";
de.UserName = "Christian Nagel\\thinkture.local";
de.Password = "password";
// use the current user credentials
var de2 = new DirectoryEntry("LDAP://DC=thinkture.DC=local");
```

即使 DirectoryEntry 对象构造成功，也并不意味着绑定成功。绑定将在第一次读取属性时发生，以避免不必要的网络流量。在首次访问对象时，您可以查看对象是否存在以及指定的用户凭据是否正确。

## 获取目录条目

既然您已经知道如何为 Active Directory 中的对象指定绑定属性，接下来可以读取对象的属性。在以下示例中，您将读取用户对象的属性。

DirectoryEntry 类具有一些用于获取对象信息的属性：Name、Guid 和 SchemaClassName 属性。首次访问 DirectoryEntry 对象的属性时，会发生绑定，并填充底层 ADSI 对象的缓存。（稍后将更详细地讨论这一点。）其他属性从缓存中读取，对于同一对象的数据，无需与服务器通信。

在以下示例中，访问了组织单位 thinkture 中通用名为 Christian Nagel 的用户对象：

```
using (var de = new DirectoryEntry())
{
    de.Path = "LDAP://magellan/CN=Christian Nagel, " +
    "OU=thinkture, DC=innovation, DC=local";
    Console.WriteLine("Name: {0}", de.Name);
    Console.WriteLine("Guid: {0}", de.Guid);
    Console.WriteLine("Type: {0}", de.SchemaClassName);
    Console.WriteLine();
} //...
```

代码片段 DirectoryServicesSamples/Program.cs

Active Directory 对象包含更多信息，可用信息取决于对象的类型；Properties 属性返回一个 PropertyCollection。每个属性本身就是一个集合，因为单个属性可以有多个值，例如，用户对象可以有多个电话号码。在这种情况下，您可以使用内部 foreach 循环遍历这些值。从 properties[name] 返回的集合是一个对象数组。属性值可以是字符串、数字或其他类型。这里，仅使用 ToString() 方法来显示值：

```
Console.WriteLine("Properties :");
PropertyCollection properties = de.Properties;
foreach (string name in properties.PropertyNames)
{
    foreach (object o in properties[name])
    {
        Console.WriteLine("{0}: {1}", name, o.ToString());
    }
}
```

