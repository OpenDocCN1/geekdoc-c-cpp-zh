

## 事务

## 本章内容

- 事务阶段和 ACID 属性
- 传统事务
- 可提交事务
- 事务提升
- 依赖事务
- 环境事务
- 事务隔离级别
- 自定义资源管理器
- Windows 8 和 Windows Server 2012 事务

## 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118314425 的“下载代码”选项卡中。本章代码分为以下主要示例：

- 事务示例
- 多线程环境事务
- 自定义资源
- Windows 8 事务

## 简介

全有或全无——这是事务的主要特征。在写入几条记录时，要么全部写入，要么全部撤销。如果写入某条记录时出现任何失败，事务中完成的所有其他操作都将回滚。

事务通常与数据库一起使用，但借助 System.Transactions 命名空间中的类，你还可以对易失性或基于内存的对象（例如对象列表）执行事务。使用支持事务的列表时，如果添加或删除对象且事务失败，列表操作会自动撤销。向基于内存的列表写入可以与向数据库写入在同一事务中完成。

自 Windows Vista 起，文件系统和注册表也支持事务。写入文件和对注册表进行更改都支持事务。

## 概述

要理解事务，可以考虑从网站订购一本书的过程。订购书籍的过程会将你想购买的书从库存中移除并放入购物车，同时将书的费用记入你的信用卡。对于这两个操作，要么两个操作都成功完成，要么两个操作都不发生。如果从库存中获取书籍时失败，则不应扣款信用卡。事务解决了此类场景。

事务最常见的用途是在数据库中写入或更新数据。在向消息队列写入消息，或向文件或注册表写入数据时，也可以执行事务。多个操作可以是单个事务的一部分。

> 注意 消息队列的类和架构以及 System.Messaging 命名空间将在第 47 章中讨论。

图 25-1 显示了事务中的主要参与者。事务由事务管理器管理和协调，资源管理器管理影响事务结果的每个资源。事务管理器与资源管理器通信以定义事务的结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_767_0.png)

图 25-1

## 事务阶段

事务的及时阶段包括活动阶段、准备阶段和提交阶段：

- 活动阶段——在活动阶段，创建事务。为资源管理事务的资源管理器可以登记到事务中。

- 准备阶段——在准备阶段，每个资源管理器都可以定义事务的结果。当事务的创建者发送提交以结束事务时，此阶段开始。事务管理器向所有资源管理器发送 Prepare 消息。如果资源管理器能够成功生成事务结果，它会向事务管理器发送 Prepared 消息。如果资源管理器准备失败，可以通过向事务管理器发送 Rollback 消息来强制回滚，从而中止事务。发送 Prepared 消息后，资源管理器必须保证在提交阶段成功完成工作。为了实现此目的，持久资源管理器必须写入包含准备状态信息的日志，以便在例如准备阶段和提交阶段之间发生断电的情况下，能够从此处继续。

- 提交阶段——当所有资源管理器都成功准备后，提交阶段开始。即从所有资源管理器接收到 Prepared 消息时。然后，事务管理器可以通过向所有参与者发送 Commit 消息来完成工作。资源管理器现在可以完成事务工作并返回 Committed 消息。

## ACID 属性

事务有特定要求；例如，即使服务器断电，事务也必须导致有效状态。事务的特征可以用 ACID 术语定义。ACID 是原子性、一致性、隔离性和持久性的四字母缩写：

- 原子性——表示一个工作单元。使用事务时，要么完整的工作单元成功，要么什么都不改变。

- 一致性——事务开始前和事务完成后的状态必须有效。在事务期间，状态可能具有临时值。

- 隔离性——并发发生的事务与事务期间更改的状态相隔离。在事务完成之前，事务 A 无法看到事务 B 的临时状态。

- 持久性——事务完成后，必须以持久方式存储。这意味着如果断电或服务器崩溃，状态必须在重新启动时恢复。

并非每个事务都需要所有四个 ACID 属性。例如，基于内存的事务（例如，向列表写入条目）可能不需要持久性；并且与外部完全隔离并非总是需要，如稍后在事务隔离级别中讨论。

> 注意 事务和有效状态可以用婚礼仪式轻松解释。一对新人站在事务协调员面前。事务协调员先问其中一方：“你愿意嫁给你这边的这个男人吗？”如果第一方同意，则询问第二方：“你愿意嫁给这个女人吗？”如果第二方拒绝，则第一方会收到回滚。此事务的有效状态只有两种：要么都结婚，要么都不结婚。如果双方都同意，事务提交，双方都处于已婚状态。如果一方拒绝，事务中止，双方都保持未婚状态。无效状态是一方已婚，另一方未婚。事务保证结果永远不会是无效状态。

## 数据库和实体类

本章中与事务一起使用的示例数据库 CourseManagement 由图 25-2 中的结构定义。Courses 表包含课程信息：课程编号和标题。CourseDates 表包含特定课程的日期，并与 Courses 表关联。Students 表包含参加课程的人员信息。CourseAttendees 表是 Students 和 CourseDates 之间的链接。它定义哪个学生参加哪个课程。

> 注意 你可以从 Wrox 网站下载本章的数据库及源代码。

![](img/9fdff676649c44eb6299d9627f96c2c3_769_0.png)

图 25-2

本章中的示例应用程序使用包含实体和数据访问类的库。Student 类包含用于定义学生的属性，例如 FirstName、LastName 和 Company（代码文件 DataLib/Student.cs）：

```
using System;
namespace Wrox.ProCSharp.Transactions
{
    [Serializable]
    public class Student
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Company { get; set; }
        public int Id { get; set; }
        public override string ToString()
        {
            return String.Format("{0} {1}", FirstName, LastName);
        }
    }
}
```

向数据库添加学生信息是在 `StudentData` 类的 `AddStudent` 方法中完成的。在此，创建一个 ADO.NET 连接以连接到 SQL Server 数据库，`SqlCommand` 对象定义 SQL 语句，并通过调用 `ExecuteNonQueryAsync` 执行命令（代码文件 DataLib/StudentData.cs）：

```
using System.Data.SqlClient;
using System.Threading.Tasks;
using System.Transactions;

namespace Wrox.ProCSharp.Transactions
{
    public class StudentData
    {
        public async Task AddStudentAsync(Student student)
        {
            var connection = new SqlConnection(
                Properties.Settings.Default.CourseManagementConnectionString);
            await connection.OpenAsync();
            try
            {
                SqlCommand command = connection.CreateCommand();
                command.CommandText = "INSERT INTO Students " +
                    "(FirstName, LastName, Company) VALUES " +
                    "(@FirstName, @LastName, @Company)";
                command.Parameters.AddWithValue("@FirstName", student.FirstName);
                command.Parameters.AddWithValue("@LastName", student.LastName);
                command.Parameters.AddWithValue("@Company", student.Company);
                await command.ExecuteNonQueryAsync();
            }
            finally
            {
                connection.Close();
            }
        }
    }
}
```

> 注意 ADO.NET 将在第 32 章“核心 ADO.NET”中详细介绍。

## 传统事务

在 `System.Transactions` 发布之前，你可以直接使用 ADO.NET 创建事务，也可以借助组件、属性和 COM+ 运行时执行事务，后者在 `System.EnterpriseServices` 命名空间中介绍。由于 COM+ 通常不再用于新应用程序，因此它不在本书的讨论范围内。

