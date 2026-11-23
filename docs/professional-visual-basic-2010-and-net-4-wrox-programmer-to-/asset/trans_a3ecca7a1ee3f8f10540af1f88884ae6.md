

当今 ASP.NET 中需要高级状态管理的功能包括以下内容：

- 成员资格
- 角色管理
- 站点导航
- 个性化
- 运行状况监视 Web 事件
- Web 部件个性化
- 配置文件保护

对于每个功能，默认情况下都提供一个或多个提供程序来定义记录该系统状态的方式。图 22-12 说明了这些提供程序。

![](img/855329d412afe94041d9d66af91073f1_805_0.png)

下一节介绍如何设置 SQL Server 以与本章介绍的多个提供程序配合使用。您可以将 SQL Server 7.0、2000、2005 或 2008 用作许多所介绍提供程序的后端数据存储（但并非所有提供程序都适用）。

## 创建应用程序服务数据库

本节和下一节的说明假设您有一个名为 SqlExpress 的 SQL Server 2005 或 2008 Express 实例。如果您有不同名称的可用实例，则需要相应地修改连接字符串。如果您根本没有 SQL Server，获取 Express 版本的最简单方法是使用 Microsoft 的 Web 平台安装程序 (www.microsoft.com/web/downloads/platform.aspx)。

您可以使用两种机制来创建应用程序服务数据库。让 Visual Studio 或其他 .NET 框架工具为您完成，或者自己动手。

第一个选项仅在您已将应用程序配置为使用本地（或用户实例）数据库来提供应用程序服务时才可用。不幸的是，工具不一致，有时会自动创建数据库，有时您需要自行创建。本章将看到两个数据库自动创建的示例：在向应用程序添加配置文件属性时由 Visual Studio 创建，以及在配置成员资格和角色信息时由 Web 站点管理工具创建。

要显式创建数据库，可以使用随 .NET Framework 一起提供的名为 aspnet_regsql.exe 的工具。此工具可以创建提供程序所需的表、角色、存储过程和其他项目。要访问此工具，请通过选择“开始” ▸“所有程序” ▸“Microsoft Visual Studio 2010” ▸“Visual Studio 工具” ▸“Visual Studio 命令提示符 (2010)”打开 Visual Studio 2010 命令提示符。请确保以管理员身份运行命令提示符。您可能需要额外权限才能创建应用程序服务数据库。打开命令提示符后，您可以访问 aspnet_regsql.exe，它可以作为命令行工具或 GUI 界面运行。

## ASP.NET SQL Server 安装向导命令行工具

命令行版本为开发人员提供了对数据库创建方式的最佳控制。使用此工具从命令行工作并不困难，所以不要被它吓倒。

在命令提示符处，键入 aspnet_regsql.exe -? 以获取可用于使用此工具的所有命令行选项列表。

## 表 22-2：常用安装向导命令行选项

| 命令选项 | 说明 |
|---|---|
| -? | 显示可用选项命令的列表。 |
| -W | 使用向导模式。如果未使用其他参数，则这是默认模式。 |
| -S <server> | 指定要使用的 SQL Server 实例。 |
| -U <login> | 指定用于登录到 SQL Server 的用户名。如果使用此选项，则还需使用 -P 命令。 |
| -P <password> | 指定用于登录到 SQL Server 的密码。如果使用此选项，则还需使用 -U 命令。 |
| -E | 提供使用当前 Windows 凭据进行身份验证的说明。 |
| -C | 指定用于连接到 SQL Server 的连接字符串。如果使用此选项，则无需使用 -U 和 -P 命令，因为它们已在连接字符串本身中指定。 |
| -A all | 添加对 ASP.NET 提供的所有可用 SQL Server 操作的支持，包括成员资格、角色管理、配置文件、站点计数器以及页面/控件个性化。 |
| -A p | 添加对使用配置文件的支持。 |
| -R all | 删除对以前已安装的所有可用 SQL Server 操作的支持。这些操作包括成员资格、角色管理、配置文件、站点计数器以及页面/控件个性化。 |
| -R p | 从 SQL Server 中删除对配置文件功能的支持。 |
| -d <database> | 指定要与应用程序服务一起使用的数据库名称。如果不指定数据库名称，则使用 aspnetdb。 |
| -sqlexportonly <filename> | 与修改 SQL Server 数据库实例不同，请将此命令与其他命令结合使用，以生成添加或删除指定功能的 SQL 脚本。此命令在指定名称的文件中创建脚本。 |

使用命令行工具而非 ASP.NET SQL Server 安装向导的 GUI 版本的一个优势是，您可以仅在数据库中安装感兴趣的功能，而不是安装所有内容（如 GUI 版本所做的那样）。例如，如果您只希望成员资格系统与 SQL Server 交互——而不希望任何其他系统（如角色管理和个性化）交互——则可以配置设置，以便仅在数据库中建立成员资格系统所需的表、角色、存储过程和其他项目。

## ASP.NET SQL Server 安装向导 GUI 工具

要访问 GUI 版本，请在 Visual Studio 命令提示符处键入以下内容：

```
aspnet_regsql.exe
```

此时，将出现 ASP.NET SQL Server 安装向导欢迎屏幕，如图 22-13 所示。

![](img/855329d412afe94041d9d66af91073f1_807_0.png)

图 22-13

单击“下一步”按钮将显示一个新屏幕，该屏幕提供两个选项：一个用于为应用程序服务配置 SQL Server，另一个用于删除应用程序服务使用的现有表（请参见图 22-14）。

![](img/855329d412afe94041d9d66af91073f1_807_1.png)

图 22-14

在此处，选择“为应用程序服务配置 SQL Server”并单击“下一步”。第三个屏幕（请参见图 22-15）要求输入登录到 SQL Server 的凭据以及要执行操作的数据库名称。数据库选项为 <default>——这意味着向导将创建名为 aspnetdb 的数据库。如果要将应用程序服务添加到现有数据库，可以从页面底部的下拉列表中选择它。

![](img/855329d412afe94041d9d66af91073f1_808_0.png)

图 22-15

完成服务器和数据库选择后，单击“下一步”。图 22-16 所示的屏幕要求您确认设置。如果一切看起来正确，请单击“下一步”按钮——否则，请单击“上一步”并更正设置。

![](img/855329d412afe94041d9d66af91073f1_808_1.png)

图 22-16

完成此操作后，您将收到一条通知，表明一切设置正确。

## 将内置提供程序连接到数据库

需要存储的内置提供程序将在 web.config 文件中查找名为 LocalSqlServer 的连接字符串条目，以确定如何连接到数据库。如果 web.config 中不存在此条目，它们将使用 machine.config 中的默认条目，该条目指示应使用本地数据库。以下是配置为使用上一节中向导创建的数据库的示例连接字符串：

```
<configuration>
  <connectionStrings>
    <clear />
    <add name="LocalSqlServer"
         connectionString="Data Source=localhost\sqlexpress;Database=aspnetdb;
         Integrated Security=SSPI" />
  </connectionStrings>
</configuration>
```

请注意 `<clear>` 元素。这是必需的，因为 `machine.config` 文件中已有一个名为 `LocalSqlServer` 的条目。必须先清除此条目，以便我们可以添加带有正确连接字符串的新条目。

与默认连接字符串一样，内置提供程序的默认设置在 `machine.config` 文件中定义。在大多数情况下，默认设置合适，您无需进行任何特定于应用程序的配置。但是，如果您想自定义各个提供程序的工作方式，可以在 `web.config` 文件中覆盖其默认设置。例如，如果您使用成员资格提供程序，并且希望最小密码长度为 12 个字符，并且在三次无效密码尝试后登录失败，则可以添加以下内容：

```
<configuration>
  <system.web>
    <membership>
      <providers>
        <clear />
        <add name="AspNetSqlMembershipProvider"
             type="System.Web.Security.SqlMembershipProvider, ..."
             connectionStringName="LocalSqlServer"
             enablePasswordRetrieval="false"
             enablePasswordReset="true"
             requiresQuestionAndAnswer="true"
             applicationName="/"
             requiresUniqueEmail="false"
             passwordFormat="Hashed"
             maxInvalidPasswordAttempts="3"
             minRequiredPasswordLength="12"
             minRequiredNonalphanumericCharacters="1"
             passwordAttemptWindow="10"
             passwordStrengthRegularExpression="" />
      </providers>
    </membership>
  </system.web>
</configuration>
```

## 成员资格和角色管理

ASP.NET 包含一个内置的成员资格和角色管理系统，可以通过代码或通过 ASP.NET 网站管理工具启动。这是一个用于对用户进行身份验证以访问页面甚至整个网站的理想系统。此管理系统不仅提供了一套用于管理用户的新 API，还提供了一些与该 API 交互的服务器控件。

