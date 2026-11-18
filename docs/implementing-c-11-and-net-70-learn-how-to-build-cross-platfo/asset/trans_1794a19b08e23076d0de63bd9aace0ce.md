

- 代码优先方法是指先编写 ORM 代码，然后从中创建关系数据库。
- 数据库优先方法是指从现有数据库生成 ORM 代码。

## 多选题

- 1. 查询和命令有什么区别？
- a. 没有区别，二者可以互换
- b. 查询用于检索数据，而命令用于操作数据
- c. 查询用于操作数据，而命令用于检索数据
- d. 查询会被记录，而命令不会

- 2. EF7 中代码优先和模型优先方法有什么区别？
- a. 二者相同
- b. EF7 中没有代码优先
- c. EF7 中没有模型优先
- d. 代码优先生成新数据库，而模型优先依赖于现有数据库

- 3. 要从现有数据库生成 EF7 模型，需要应用什么方法？
- a. 代码优先
- b. 模型优先
- c. 架构优先
- d. 数据库优先

- 4. 什么是数据库规范化？
- a. 消除冗余条目的过程
- b. 使每个表包含尽可能少列的过程
- c. 以上全部
- d. 以上都不是

## 答案

- 1. b
- 2. c
- 3. d
- 4. c

## 关键术语

- RDBMS：关系数据库管理系统。
- SQL Server：来自 Microsoft 的关系数据库管理系统。
- Oracle Database：来自 Oracle 的商业关系数据库管理系统。
- MySQL：来自 Oracle 的半商业轻量级关系数据库管理系统。
- PostgreSQL：一个高级开源关系数据库管理系统。
- SQL：用于与 RDBMS 交互的结构化查询语言。
- ORM：对象关系映射器。一个将代码中的对象（例如，类）映射到数据库中的对象（例如，表）的框架。
- Entity Framework 7：主要的 .NET ORM，由 Microsoft 与 .NET 本身一起开发。
- 代码优先：一种设置 ORM 的方法，先编写代码，随后生成数据库。
- 数据库优先：一种通过从现有数据库生成代码来设置 ORM 的技术。

## 加入我们图书的 Discord 空间

加入图书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_163_0.png)

## 第 6 章
## .NET 上的 Web 应用程序类型

## 简介

.NET 拥有自己的 Web 应用程序开发框架，名为 ASP.NET Core。**活动服务器页面 (ASP)** 及其初始版本（现称为 ASP 经典版）由半静态文件组成，这些文件混合了 HTML 标记和服务器端代码。此后，一个高级版本被创建并命名为 ASP.NET。在此版本中，开发人员不再需要将客户端标记和服务器端代码合并在同一文件中。他们可以将前端和后端组件分离到不同的文件中，从而保持清晰的关注点分离，并使代码更易读、更易维护。新框架还自带了常用架构模式（如 MVC）的实现，因此开发人员不再需要手动应用它们。

ASP.NET 的一个主要缺点是它仅适用于 Windows，就像当时的其余 .NET Framework 一样。但这一切在 2016 年发生了改变，当时跨平台的 .NET Core 诞生了。一个新版本的 ASP.NET 被创建出来，可部署在任何主要操作系统上，而不仅仅是 Windows。这个新框架变体被命名为 ASP.NET Core。

ASP.NET Core 是一个不断发展的 Web 应用程序开发框架。在本章中，我们将介绍 ASP.NET Core 上可用的所有应用程序模板。在此过程中，我们将查看其版本 7 中引入的最新功能。

## 结构

在本章中，我们将讨论 ASP.NET Core 7 的最新功能，其中将包括以下主题：

- ASP.NET Core 基础
- ASP.NET Core 上的 Web API
- ASP.NET Core 上的 MVC
- ASP.NET Core 上的 Razor 页面

## 目标

本章结束时，您将学会如何使用 ASP.NET Core 的所有主要 Web 应用程序类型，并熟悉框架版本 7 中添加的最新功能。

## 先决条件

要跟随本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器：
- 熟悉 C# 基础知识

如果您尚未安装上述任何依赖项，可以使用第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章还对 C# 基础知识进行了回顾。

## ASP.NET Core 基础

ASP.NET Core 项目模板默认在 .NET SDK 中可用。但是，如果您使用 Visual Studio 2022 并希望从 GUI 创建 ASP.NET Core 项目，可能需要通过 Visual Studio Installer 启用 Web 开发工作负载。为此，您需要打开 Visual Studio Installer，单击 Visual Studio 2022 实例旁边的 Modify 按钮，并选择 ASP.NET 和 Web 开发工作负载进行安装，如图 6.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_166_0.png)

图 6.1：在 Visual Studio Installer 中启用 ASP.NET Core 工作负载

完成所有必需组件的安装后，我们可以创建一个基本的 ASP.NET Core 应用程序，并了解其结构。

## 基本 ASP.NET Core 应用程序结构

让我们使用 ASP.NET Core Empty 项目模板创建一个项目，并将其命名为 BasicAspNetCoreApp。如果您使用 .NET CLI，可以通过执行以下命令来完成：

```
dotnet new web -o BasicAspNetCoreApp
```

创建后，您的项目将具有图 6.2 所示的结构：

![](img/265a42bff2d6586a2228a1507e329219_166_1.png)

图 6.2：ASP.NET Core 项目的基本结构

名为 appsettings.json 的文件是保存应用程序设置的主文件。也可以有特定于环境的变体，例如 appsettings.Development.json。如果应用程序在运行的机器上将 ASPNETCORE_ENVIRONMENT 变量设置为与文件名后缀相同的值，则特定于环境的文件将覆盖主文件。

还有一个包含 launchSettings.json 文件的 Properties 文件夹。该文件主要用于开发环境，并设置应用程序的托管规则。例如，图 6.3 中的设置允许应用程序在 IIS Express 和名为 Kestrel 的内置 Web 服务上托管：

```
{
    "iisSettings": {
        "windowsAuthentication": false,
        "anonymousAuthentication": true,
        "iisExpress": {
            "applicationUrl": "http://localhost:12138",
            "sslPort": 44317
        }
    },
    "profiles": {
        "BasicConsoleApp": {
            "commandName": "Project",
            "dotnetRunMessages": "true",
            "launchBrowser": true,
            "launchUrl": "http://localhost:5051/http://localhost:5051",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        },
        "IIS Express": {
            "commandName": "IISExpress",
            "launchBrowser": true,
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        }
    }
}
```

图 6.3：launchSettings.json 文件示例

如果在 IIS Express 上托管，未使用证书时应用程序可通过 http://localhost:12138 访问，使用 SSL 证书时则通过 https://localhost:44317 访问。对于 Kestrel 托管的应用程序，这些值分别为 http://localhost:5051 和 https://localhost:7051。

要在开发机器上运行带有 SSL 证书的应用程序，需要将开发证书设置为受信任。您可以通过 IDE 或通过 .NET CLI 在 Mac OS 或 Windows 上执行以下命令来完成：

```
dotnet dev-certs https --trust
```

如果您使用的是 Linux，命令将有所不同，并取决于您使用的特定发行版。

最后，我们有一个 Program.cs 文件，它是标准 .NET 应用程序入口点。其内容如下所示：

```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
```

