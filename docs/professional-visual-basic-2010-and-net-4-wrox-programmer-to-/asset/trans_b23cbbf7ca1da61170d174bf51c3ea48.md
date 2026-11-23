

| CLASS | DESCRIPTION |
|---|---|
| EnvironmentPermissionAttribute | 允许通过代码为环境变量添加安全操作 |
| FileDialogPermission | 控制通过文件对话框打开文件的功能 |
| FileDialogPermissionAttribute | 允许通过代码为文件对话框添加安全操作 |
| FileIOPermission | 控制在文件系统中读取和写入文件的功能 |
| FileIOPermissionAttribute | 允许通过代码为文件访问尝试添加安全操作 |
| GacIdentityPermission | 定义来自全局程序集缓存 (GAC) 的文件的标识权限 |
| GacIdentityPermissionAttribute | 允许为源自 GAC 的文件添加安全操作 |
| HostProtectionAttribute | 允许使用主机安全操作来确定主机保护要求 |
| IsolatedStorageFilePermission | 控制对应用程序隔离存储区内私有虚拟文件系统的访问 |
| IsolatedStorageFilePermissionAttribute | 允许通过代码为私有虚拟文件系统添加安全操作 |
| IsolatedStoragePermission | 控制对应用程序隔离存储区的访问 |
| IsolatedStoragePermissionAttribute | 允许为应用程序隔离存储区添加安全操作 |
| KeyContainerPermission | 控制对密钥容器的访问 |
| KeyContainerPermissionAccessEntry | 定义特定密钥容器的访问权限 |
| KeyContainerPermissionAccessEntryCollection | 表示 KeyContainerPermissionAccessEntry 对象的集合 |
| KeyContainerPermissionAccessEntryEnumerator | 表示 KeyContainerPermissionAccessEntryCollection 对象中包含的对象的枚举器 |
| KeyContainerPermissionAttribute | 允许为密钥容器添加安全操作 |
| MediaPermission | 与访问音频、视频和图像功能相关的权限集。WPF 利用此功能。 |
| MediaPermissionAttribute | 允许代码设置与 MediaPermission 集相关的权限 |
| PermissionSetAttribute | 允许为权限集添加安全操作 |
| PrincipalPermission | 控制验证活动主体的功能 |
| PrincipalPermissionAttribute | 允许验证特定用户。安全主体是用于建立安全身份的用户和角色组合。 |
| PublisherIdentityPermission | 允许基于软件发布者身份的访问 |
| PublisherIdentityPermissionAttribute | 允许为软件发布者定义安全性 |
| ReflectionPermission | 控制对给定类型非公共成员的访问 |
| ReflectionPermissionAttribute | 允许为给定类型的公共和非公共成员定义安全性 |
| RegistryPermission | 控制对注册表项和值的访问 |
| RegistryPermissionAttribute | 允许为注册表定义安全性 |
| ResourcePermissionBase | 控制使用代码访问安全权限的功能 |
| ResourcePermissionBaseEntry | 允许定义代码访问安全权限集的最小部分 |
| SecurityAttribute | 控制哪些安全特性表示代码；用于在创建程序集时控制安全性 |
| SecurityPermission | 此集合在代码中用于指定将定义访问权限的一组权限。 |
| SecurityPermissionAttribute | 允许安全权限标志的安全操作 |
| StorePermission | 控制对包含 X.509 证书的存储区的访问 |
| StorePermissionAttribute | 允许为访问包含 X.509 证书的存储区添加安全操作 |
| StrongNameIdentityPermission | 定义创建强名称的权限级别 |
| StrongNameIdentityPermissionAttribute | 允许在 StrongNameIdentityPermission 集上定义安全性 |
| StrongNamePublicKeyBlob | 与强名称关联的公钥信息 |
| TypeDescriptorPermission | 控制对 TypeDescriptor 类部分信任访问的权限集 |
| TypeDescriptorPermissionAttribute | 允许在 TypeDescriptorPermission 集上定义安全性 |
| UIPermission | 控制对用户界面和 Windows 剪贴板使用的访问 |
| UIPermissionAttribute | 允许为 UI 界面和剪贴板使用添加安全操作 |
| UrlIdentityPermission | 与代码源 URL 的身份及相关权限关联的权限集 |
| UrlIdentityPermissionAttribute | 允许在 UrlIdentityPermission 集上定义安全性 |
| WebBrowserPermission | 控制创建 WebBrowser 控件的功能 |
| WebBrowserPermissionAttribute | 允许在 WebBrowserPermission 集上定义安全性 |
| ZoneIdentityPermission | 定义代码源区域的标识权限 |
| ZoneIdentityPermissionAttribute | 允许在 ZoneIdentityPermission 集上定义安全性 |

## 代码访问权限

代码访问权限通过 System.Security 命名空间中的 CodeAccessPermission 类进行控制。公共语言运行库 (CLR) 广泛使用代码访问权限来管理和保护操作环境。

代码访问权限授予和拒绝对操作系统部分（例如文件系统）的访问，但尽管您的代码可以请求权限更改，存在一个关键限制。使用此 API 的代码可以请求降低当前执行代码的用户权限，但 API 不会授予用户在其当前上下文中或基于 CLR 提供的权限中不拥有的权限。

当代码从网站下载，用户随后尝试运行该代码时，CLR 可以选择限制该代码的权限，因为默认情况下不应信任该代码。例如，如果操作系统不信任该代码，则请求访问系统注册表将被拒绝。因此，应用程序开发人员使用代码访问安全性的主要目的是根据用户当前正在执行的操作上下文，限制用户已拥有的权限。代码访问安全性利用了各种安全类别中使用的许多相同核心安全方法，其中许多在表 32-3 中有所描述。

| METHOD | DESCRIPTION |
|---|---|
| Assert | 将权限设置为完全访问，以便即使调用者未获授权访问该资源，也可以访问特定资源 |
| Copy | 复制权限对象 |
| Demand | 除非调用链中所有调用者均已获授权以特定方式访问该资源，否则返回异常 |
| Deny | 在早期版本的 .NET 中，您会使用此方法显式拒绝访问。这仍然有效，但正在逐渐弃用，应避免使用。 |
| Equals | 确定给定对象是否是当前对象的同一实例 |
| FromXml | 根据特定的 XML 编码建立权限集。此方法接受的参数是 XML 编码。 |
| Intersect | 返回两个权限对象共有的权限 |
| IsSubsetOf | 返回一个结果，指示当前权限对象是否是指定权限的子集 |
| PermitOnly | 指定即使程序集用户已获授权访问基础对象的其他权限，也只能访问此权限集中的权限。这是使用自定义权限集时较常见的权限级别之一。 |
| RevertAll | 撤销所有先前的 assert、deny 或 permit-only 方法 |
| RevertAssert | 撤销所有先前的 assert 方法 |
| RevertDeny | 撤销所有先前的 deny 方法 |
| RevertPermitOnly | 撤销所有先前的 permit-only 方法 |
| Union | 创建两个权限对象的并集权限 |

## 标识权限

标识权限是用于标识程序集的信息片段，也称为证据。证据的示例包括程序集的强名称或与程序集关联的数字签名。

