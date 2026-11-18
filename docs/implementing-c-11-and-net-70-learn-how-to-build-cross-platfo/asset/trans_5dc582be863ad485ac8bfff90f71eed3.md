

一旦我们保存设置，所有所需的Kubernetes组件都将被安装，包括kubectl。

## 向Kubernetes集群添加服务

一旦我们的本地Kubernetes集群安装完成，可以通过在终端中执行以下命令来验证它：

```
kubectl --help
```

如果没有错误，我们就可以开始在Kubernetes集群中部署容器。首先，我们可以通过执行kubectl create deployment命令来部署特定的Docker容器。以下示例从名为basiccontainerapp:1.0.0的Docker镜像部署一个名为basic-service的服务。

```
kubectl create deployment basic-service --image basiccontainerapp:1.0.0
```

接下来，我们可以执行以下命令来暴露服务的80端口：

```
kubectl expose deployment basic-service --type=NodePort --port=80
```

我们可以通过执行以下命令来查看任何给定服务的信息：

```
kubectl get services basic-service
```

此命令的输出应类似于以下内容：

| 名称 | 类型 | 集群IP | 外部IP | 端口 | 存在时间 |
|---|---|---|---|---|---|
| basic-service | NodePort | 10.109.141.219 | <none> | 80:31546/TCP | 50s |

为了使服务从外部可访问，我们需要将其内部暴露的端口转发到主机上的一个端口。我们可以通过执行以下命令，将服务先前暴露的80端口转发到主机的7080端口：

```
kubectl port-forward service/basic-service 7080:80
```

现在，我们可以通过在浏览器中导航到以下地址来测试我们的设置：

http://localhost:7080

如果我们想要删除Kubernetes集群，可以在Windows的Docker Desktop中取消勾选“启用Kubernetes”选项并保存设置。如果我们使用Mac或Linux，可以通过执行以下命令来停止集群中的所有服务：

```
minikube stop
```

然后我们可以执行以下命令来删除所有服务。

```
minikube delete --all
```

这结束了构建和编排Docker容器的概述。让我们总结一下我们所学到的内容。

## 结论

在本章中，我们介绍了容器化.NET应用程序的过程。我们了解到，为此目的使用的主要容器化工具是Docker，并且.NET 7 SDK内置了对它的支持。

我们学习了如何安装Docker、编写Dockerfile脚本，以及如何将.NET应用程序构建为Docker容器。我们使用各种GUI工具和命令行界面介绍了此过程。

我们还介绍了编排由容器化微服务组成的分布式应用程序的过程。我们查看了三种行业标准工具来实现此目的：Docker Compose，它允许我们一起运行容器；Docker Swarm，它允许我们缩放单个服务；以及Kubernetes，它带有许多高级编排功能。对于每种工具，我们都查看了如何在开发环境中运行它。

这结束了关于C# 11和.NET 7核心功能的图书。

## 要点总结

- Docker 是一种允许在容器中部署应用程序的技术。
- 每个容器将包括应用程序及其最基本的操作系统依赖项。
- 容器内的应用程序通常无法从外部访问，除非它有端口映射，并将其内部文件夹绑定挂载到主机上的特定文件夹。
- 容器化在分布式应用程序中特别有用，这些应用程序可以通过Docker Swarm或Kubernetes进行编排。

## 选择题

- 1. Docker容器和Docker镜像之间有什么区别？
  - a. 它们可以互换
  - b. 容器是Docker镜像的仓库
  - c. 镜像表示容器处于被动状态的数据，而容器表示正在运行的应用程序
  - d. 容器表示镜像处于被动状态的数据，而镜像表示正在运行的应用程序

- 2. 可以使用什么系统来编排Docker容器？
  - a. Docker Swarm
  - b. Kubernetes
  - c. 以上皆是
  - d. Cron

- 3. 使用容器化有哪些好处？
  - a. 在所有环境中行为一致
  - b. 将应用程序与任何潜在的意外副作用来源隔离
  - c. 应用程序易于部署和编排
  - d. 以上全部

- 4. 在Docker中使用多阶段镜像构建过程的主要好处是什么？
  - a. 将运行时与构建SDK和构建特定依赖项分开
  - b. 改善可读性
  - c. 遵循通用标准
  - d. 这样做没有实际好处

## 答案

- 1. c
- 2. c
- 3. d
- 4. a

## 关键术语

- Docker：一种允许将应用程序打包到称为容器的隔离环境中的系统。
- Docker容器镜像：一个预构建的软件片段，包含应用程序及其操作系统依赖项，可以作为容器启动。
- Docker容器：一个可执行文件，包括主应用程序和允许应用程序运行的核心操作系统组件。
- Docker镜像仓库：一种存储可拉取的Docker容器镜像的系统。
- Dockerfile：一个规定如何构建Docker镜像的文件。
- 绑定挂载：将Docker容器内的文件和文件夹映射到主机内文件和文件夹的过程。
- 编排：协调分布式应用程序的组件以作为一个单元工作的过程。
- Docker Swarm：一组协同工作作为单个集群的物理或虚拟机器，可以编排一组Docker容器。
- Kubernetes：一种重量级容器编排系统，适用于分布式应用程序的大规模生产部署。

## 加入我们图书的Discord空间

加入图书的Discord工作区，获取最新更新、优惠、全球技术动态、新版本以及与作者的会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_335_0.png)

## 索引

- 符号
- .NET 7 1
- 中央包管理器 51, 52
- CLI工具改进 48, 50
- 开发环境，设置 2
- Microsoft.Extensions 可空性 74
- MSBuild自定义类型序列化 75
- NativeAOT 50, 51
- 可观测性改进 69, 70
- 已弃用和非可空端点 75
- PatternContext约束 75
- SDK和构建工具 48
- System和Microsoft库更新 52
- .NET 7应用程序创建 10
  - 创建，通过CLI 10, 11
  - 创建，通过IDE GUI 11-13
- .NET 7项目结构类，添加 15-18
- 入口点，修改 18-20
- 接口，添加 15-18
- 概述 14
- 结构体对象，添加 14, 15
- .NET 7 SDK 3
- .NET SignalR客户端演示 224-228
- A
- Active Server Pages (ASP) 139
- 预先编译（AOT）50
- 异常检测 277
- 异常检测指标 ROC曲线下面积 280
- 检测率，在误正计数处 280
- 使用Docker Swarm编排应用程序 301
- 人工智能（AI）259
- ASP.NET Core 139
- 应用程序结构 141-143
- 基础 140, 141
- B
- 二分类 267-269
- 二分类指标 278
- 准确率 278
- 曲线下面积（AUC）278
- 精确率-召回率曲线下面积（AUCPR）278
- F1分数 278
- Blazor 89, 181
- Blazor Server 181
- Blazor WebAssembly 181
  - 在.NET MAUI上使用 89-91
- Blazor Server
  - 自定义元素 201, 202
  - 空Blazor Server模板 204
  - Razor组件生命周期 202, 203
  - 设置 200, 201
- Blazor WebAssembly
  - 预先编译（AoT）编译 193, 194
  - 使用代码隐藏方法 187-190
  - 默认Blazor WebAssembly项目模板 194
  - JavaScript互操作 190-192
  - 概述 186, 187
  - 参数，传递到Razor组件 192, 193
- Blazor WebAssembly, on ASP.NET Core
  - 表单验证 196-199
  - 托管Blazor WebAssembly，添加 195, 196
  - 托管 195
  - NavigationManager类 199, 200
- C#
  - C# 11
    - 访问修饰符 25
    - 基础 21
    - 控制流 23, 24
    - 自定义类型 24
    - 泛型特性 32
    - 内置数据类型 21-23
    - 新字符串操作 39-43
    - 序列模式匹配 35
    - 结构体自动默认值 30-32
  - 中央包管理器 51
  - 聚类 276
  - 聚类指标
    - 平均距离 280
    - Davies Bouldin指数 280
    - 归一化互信息 280
  - 代码编辑器 4
  - 代码优先方法，EF7 113
  - 数据库上下文，添加 117-120
  - 数据库创建，通过运行应用程序 125
  - 数据库创建脚本，添加 120-124
  - Entity Framework代码，添加 114
  - 实体对象，添加 114-117
  - 创建、读取、更新、删除（CRUD）操作 174

