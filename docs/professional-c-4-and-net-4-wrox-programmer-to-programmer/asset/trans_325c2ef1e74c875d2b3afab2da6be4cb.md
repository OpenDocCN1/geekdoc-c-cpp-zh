

当前登录用户。regedit 通过在树形视图中使用打开的文件夹图标显示正在检查的键。

![](img/70ec1e507fa16a933b9a183760a019c9_869_0.png)

## 图 29-17

HKCU\Control Panel\Appearance 键设置了三个命名值，尽管默认值不包含任何数据。屏幕截图中标记为 Type 的列详细说明了每个值的数据类型。注册表项可以格式化为三种数据类型之一：

- REG_SZ（大致对应 .NET 字符串实例；匹配并不精确，因为注册表数据类型不是 .NET 数据类型）
- REG_DWORD（大致对应 uint）
- REG_BINARY（字节数组）

在注册表中存储数据的应用程序会通过创建多个注册表键来实现，这些键通常位于 HKEY_LOCAL_MACHINE\<CompanyName> 键下。请注意，这些键不一定需要包含任何数据。有时，键存在这一事实本身就提供了应用程序所需的数据。

## .NET 注册表类

可以通过 Microsoft.Win32 命名空间中的两个类访问注册表：Registry 和 RegistryKey。RegistryKey 实例表示一个注册表键。该类实现了用于浏览子键、创建新键，或读取或修改键中值的方法——换句话说，就是你通常希望对注册表键执行的所有操作，包括为键设置安全级别。RegistryKey 是你在使用注册表时大部分工作会用到的类。相比之下，Registry 是一个允许对注册表键进行单次访问以进行简单操作的类。Registry 类的另一个作用是提供表示顶级键（即不同的配置单元）的 RegistryKey 实例，以便你能够浏览注册表。Registry 通过静态属性提供这些实例，共有七个，分别名为 ClassesRoot、CurrentConfig、CurrentUser、DynData、LocalMachine、PerformanceData 和 Users。哪个属性对应哪个配置单元应该是显而易见的。

例如，要获取表示 HKLM 键的 RegistryKey 实例，你可以这样写：

```
RegistryKey hklm = Registry.LocalMachine;
```

获取 RegistryKey 对象引用的过程称为打开键。

虽然你可能会期望 RegistryKey 公开的方法与 DirectoryInfo 实现的方法相似，因为注册表具有与文件系统类似的层次结构，但实际上并非如此。通常，访问注册表的方式与使用文件和文件夹的方式不同，RegistryKey 实现了反映这一点的方法。最明显的区别在于如何在注册表的给定位置打开注册表键。Registry 类没有可供使用的公共构造函数，也没有任何方法允许你根据键名直接访问某个键。相反，你需要从相关配置单元的顶部向下浏览到该键。如果要实例化 RegistryKey 对象，唯一的方法是从 Registry 的相应静态属性开始，然后向下操作。例如，如果要读取 HKLM\Software\Microsoft 键中的某些数据，可以这样获取其引用：

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkmicrosoft = hklm.OpenSubKey("Microsoft");
```

以这种方式访问的注册表键将为你提供只读访问权限。如果要向键写入（包括向其值写入，或创建或删除其直接子项），则需要使用 OpenSubKey() 的另一个重载，该重载接受第二个参数（类型为 bool），用于指示是否需要对键进行读写访问。例如，如果要能够修改 Microsoft 键（并假设你是系统管理员），可以这样写：

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.OpenSubKey("Software");
RegistryKey hkmicrosoft = hklm.OpenSubKey("Microsoft", true);
```

顺便说一句，因为此键包含 Microsoft 应用程序使用的信息，在大多数情况下，你可能不应该修改这个特定的键。

OpenSubKey() 方法是你在期望键存在时调用的方法。如果键不存在，它将返回 null 引用。如果要创建键，应该使用 CreateSubKey() 方法（该方法通过返回的引用自动为你提供对键的读写访问权限）：

```
RegistryKey hklm = Registry.LocalMachine;
RegistryKey hkSoftware = hklm.CreateSubKey("Software");
RegistryKey hkdme = hkSoftware.CreateSubKey("MyOwnSoftware");
```

CreateSubKey() 的工作方式非常有趣。如果键不存在，它会创建该键；但如果键已存在，它会悄悄返回一个表示现有键的 RegistryKey 实例。该方法以这种方式行为的原因与你通常使用注册表的方式有关。注册表总体上包含长期数据，例如 Windows 和各种应用程序的配置信息。因此，你很少会遇到需要显式创建键的情况。

更常见的情况是，你的应用程序需要确保注册表中存在某些数据——换句话说，如果相关键不存在则创建它们，如果已存在则不执行任何操作。CreateSubKey() 完美满足了这一需求。例如，与 FileInfo.Open() 的情况不同，使用 CreateSubKey() 不会意外删除任何数据。如果你的意图是删除注册表键，则需要调用 RegistryKey.DeleteSubKey() 方法。考虑到注册表对 Windows 的重要性，这是合理的。你最不希望的就是在调试 C# 崩溃调用时，不小心删除几个重要键而完全损坏 Windows！

找到要读取或修改的注册表键后，可以使用 SetValue() 或 GetValue() 方法来设置或获取其中的数据。这两个方法都接受一个字符串作为参数，用于指定值的名称，而 SetValue() 还需要一个包含值详细信息的额外对象引用。由于该参数定义为对象引用，它实际上可以是你想要的任何类的引用。SetValue() 将根据实际提供的类类型来决定是将值设置为 REG_SZ、REG_DWORD 还是 REG_BINARY 类型。例如：

```
RegistryKey hkdme = hkSoftware.CreateSubKey("MyOwnSoftware");
hkdme.SetValue("MyStringValue", "Hello World");
hkdme.SetValue("MyIntValue", 20);
```

此代码为键设置两个值；MyStringValue 的类型为 REG_SZ，MyIntValue 的类型为 REG_DWORD。这里你将考虑的只有这两种类型，并在后面展示的示例中使用。

RegistryKey.GetValue() 的工作方式大致相同。它定义为返回对象引用，这意味着如果检测到值的类型为 REG_SZ，它可以实际返回字符串引用；如果值的类型为 REG_DWORD，则返回 int：

```
string stringValue = (string)hkMyKey.GetValue("MyStringValue");
int intValue = (int)hkMyKey.GetValue("MyIntValue");
```

最后，在读取或修改数据完成后，关闭键：

```
hkMyKey.Close();
```

RegistryKey 实现了大量方法和属性。下表列出了最有用的属性。

| 属性 | 说明 |
|---|---|
| Name | 键的名称（只读） |
| SubKeyCount | 此键的子项数量 |
| ValueCount | 键包含的值的数量 |

下表列出了最有用的方法。

| 方法 | 用途 |
|---|---|
| Close() | 关闭键。 |
| CreateSubKey() | 创建指定名称的子键（如果已存在，则打开它）。 |
| DeleteSubKey() | 删除指定的子键。 |
| DeleteSubKeyTree() | 递归删除子键及其所有子项。 |
| DeleteValue() | 从键中删除指定名称的值。 |
| GetAccessControl() | 删除指定注册表键的 ACL。此方法在 .NET Framework 2.0 中添加。 |
| GetSubKeyNames() | 返回一个字符串数组，包含子键的名称。 |
| GetValue() | 返回指定名称的值。 |
| GetValueKind() | 返回要检索其注册表数据类型的指定名称的值。此方法在 .NET Framework 2.0 中添加。 |
| GetValueNames() | 返回一个字符串数组，包含键中所有值的名称。 |
| OpenSubKey() | 返回表示指定子键的 RegistryKey 实例的引用。 |
| SetAccessControl() | 允许你将 ACL 应用到指定的注册表键。 |
| SetValue() | 设置指定名称的值。 |

## 读写隔离存储

除了能够读写注册表之外，另一个选择是读写所谓的隔离存储中的值。如果你在向注册表或磁盘写入数据时遇到问题，那么隔离存储就是你应该转向的地方。你可以使用隔离存储来轻松存储应用程序状态或用户设置。

将隔离存储视为一个虚拟磁盘，你可以在其中保存仅由创建它们的应用程序或其他应用程序实例共享的项目。隔离存储有两种访问类型。第一种是用户和程序集。

通过用户和程序集访问隔离存储时，计算机上有一个存储位置，可通过多个应用程序实例访问。访问通过用户标识和应用程序（或程序集）标识来保证。图 29-18 显示了这一点。

