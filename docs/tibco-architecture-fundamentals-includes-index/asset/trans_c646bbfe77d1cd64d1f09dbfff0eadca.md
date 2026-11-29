

从运行时角度来看，管理员实际上是在专用ActiveMatrix节点中运行的ActiveMatrix组件。管理员的用户界面通过Web浏览器直接与管理员交互提供。关联数据库用作部署和配置信息的暂存位置。ActiveMatrix Service Bus包含可用于此目的的HyperSQL数据库，但仅推荐在开发环境中使用。测试和生产环境应使用生产数据库，例如Oracle或Microsoft SQL Server。

TIBCO Business Studio ActiveMatrix SOA Edition为ActiveMatrix提供开发环境。Business Studio基于Eclipse，并使用服务组件架构（SCA）图形表示法来指定ActiveMatrix设计。

## TIBCO ActiveMatrix Service Grid

TIBCO ActiveMatrix Service Grid产品构建于ActiveMatrix Service Bus之上，并包含Service Bus的所有元素（图9-8）。Service Grid仅添加了四种实现类型：Java、C++、WebApp和Spring。Java实现类型使得可以创建在ActiveMatrix节点（即Java运行时环境）中执行的组件的Java实现。C++实现类型使得用C++编写的组件可以从基于Java的ActiveMatrix节点中访问。C++代码本身在单独的进程中运行。Spring实现类型允许带有Spring扩展的Java代码在ActiveMatrix节点中运行。WebApp实现类型允许由JavaServer Pages（JSP）和Java servlet组成的Web应用程序在ActiveMatrix节点中运行。WebApp实现类型公开HTTP（或HTTPS）接口，供浏览器交互。有关这些实现类型的更多详细信息，请参阅产品手册。

- 有关Spring的概述，请参阅Craig Walls，Spring in Action，Second Edition，Greenwich, CT: Manning Publications（2008）。

![](img/a5bd06048ef97205a9f6cf516fba3841_109_0.png)

图9-8：TIBCO ActiveMatrix Service Grid

## ActiveMatrix环境和管理

### 运行时环境的视角

在部署方面，组织和管理元素通常有两种常见的思考方式：逻辑方式和物理方式。逻辑方法将以某种方式相关的元素分组。这种分组通常包括已部署的元素（来自项目）以及当前正在部署的元素。

物理方法按元素运行的特定物理环境对元素进行分组。传统上，环境一直是物理机，但技术演进已将虚拟机和潜在的单个应用服务器实例作为替代方案加入。

IT部门需要这两种分组方式。逻辑分组允许你从功能角度管理事物，而物理分组帮助你管理物理环境。出于此原因，TIBCO ActiveMatrix同时支持这两种方法。

### 逻辑环境

ActiveMatrix解决方案部署到节点中。在典型的解决方案生命周期中，相同的设计可能部署到多个不同的环境：开发、测试、生产等等。为支持这一点，ActiveMatrix提供了环境的概念，它只是节点的逻辑分组（图9-9）。每个节点恰好属于一个ActiveMatrix环境。在大多数情况下，当你在ActiveMatrix文档中看到“environment”术语时，讨论的就是这种逻辑分组。

### 物理环境

当然，AMX节点也需要位于某个物理环境中。图9-10显示了ActiveMatrix中物理环境的组织方式。物理环境包含一个或多个ActiveMatrix主机，每个主机都有若干个与其关联的节点。主机是一个管理实体，用于管理其关联的节点以及该物理环境中的所有相关文件。在TIBCO文档中，“instance”术语指物理环境。

在基础产品配置中，物理环境只是一个操作系统实例，主机和节点是在操作系统下运行的独立可执行文件。独立节点是单独的Java运行时环境（JRE）。然而，

![](img/a5bd06048ef97205a9f6cf516fba3841_110_0.png)

图9-9：ActiveMatrix逻辑环境结构

![](img/a5bd06048ef97205a9f6cf516fba3841_111_0.png)

图9-10：ActiveMatrix执行环境组织

产品的架构设计使得未来版本可能能够支持诸如应用服务器实例之类的物理环境。在这样的环境中，主机及其关联节点将是应用服务器内的逻辑实体，而不是独立可执行文件。从术语角度来看，在ActiveMatrix产品文档中，物理环境通常被称为实例。

每个节点恰好属于一个逻辑环境和一个物理环境。单个ActiveMatrix逻辑环境可以在多个物理环境中拥有节点。多台机器上的节点可以是单个逻辑环境的一部分。相反，属于多个逻辑环境的节点可以存在于同一物理环境中。如果你为开发和测试设有独立的逻辑环境，则可以在同一台机器上同时拥有开发节点和测试节点。

### 管理组织

管理任务由TIBCO ActiveMatrix Administrator管理（图9-11）。管理员本身是一个ActiveMatrix

图9-11：ActiveMatrix管理

**ActiveMatrix 环境（逻辑）**
- environments: 环境名称

**ActiveMatrix 节点**

**ActiveMatrix 主机**
- 系统主机
- 其他主机

**物理环境（实例）**

**ActiveMatrix 复合 ActiveMatrix 管理员**

**EMS 服务器**

**凭据服务器密钥库**

**数据库**
- *有效载荷服务数据库*
- *监控数据库*
- *身份验证域数据库*
- *日志服务数据库*
- *管理员数据库*

在其自身逻辑环境中运行的复合。这个逻辑环境称为系统环境，包含一个名为系统节点的单个节点，管理员部署在该节点上。该节点在物理环境中运行，该环境中的主机称为系统主机。请注意，这个物理环境，特别是在开发中，还可能包含属于其他逻辑环境的其他节点。

每个主机关联一个管理员。物理环境中的所有管理活动均由与管理员关联的主机执行。这包括属于该主机的节点的创建、配置、删除、启动和停止（稍后将详细介绍）。

管理员使用多个支持组件：凭据服务器密钥库、一个或多个数据库，以及一台或两台EMS服务器。如图所示，数据库可以扮演五种不同的角色。扮演每个角色的实际数据库是单独指定的，因此可以使用一到五个数据库。同样，EMS服务器扮演两种不同的角色，这些角色可以由单个共用服务器或独立的EMS服务器扮演。

### ActiveMatrix文件系统文件夹结构

你有时可能需要知道ActiveMatrix在文件系统中存储信息的位置。本节提供快速概述。

ActiveMatrix创建了两种文件夹结构。一种是在安装产品时创建的*安装文件夹*。安装过程中创建的所有文件都放置在此文件夹中。无论ActiveMatrix最终将在多少台机器上运行，你通常只需要一个安装文件夹。在Windows上，默认位置是`C:\Program Files\tibco`。

另一个文件夹是*配置文件夹*。其位置在安装过程结束时运行TIBCO配置工具（TCT）时指定。此工具用于创建ActiveMatrix主机及其管理员的系统节点。该工具可以将这些组件放置在任何物理环境中，配置过程中创建的所有文件都放置在该物理环境中的此文件夹中。配置文件夹的默认位置在`C:\Program Data\amx-3`下。

图9-12显示了配置文件夹的子结构。`amx-3/data/admin`下的区域分为三个部分。该

