
稍后我们将简要介绍。但首先，我们将看一下可以通过使用 Docker Compose 实现的更基本的编排类似功能。

## 使用 Docker Compose 进行基本编排

Docker Compose 是随 Docker 一起提供的工具。它使用 YAML 文件一起启动多个 Docker 容器。还有其他一些编排功能，例如能够按特定顺序启动容器，并预先配置单个容器，以便在因错误停止时重新启动。但这些是 Docker Compose 的局限性。

要使用 Docker Compose，我们需要创建一个 YAML 文件。按照惯例，该文件名为 docker-compose.yml。但我们可以给它任何名称。如果这样做，我们将需要在 Docker Compose 命令中显式指定它。

如果你在 Windows 机器上工作并将 Visual Studio 用作 IDE，你可以通过右键单击项目，单击“添加 | 容器编排支持”来为应用程序添加 Docker Compose 编排支持，如图 11.3 所示：

![](img/265a42bff2d6586a2228a1507e329219_327_0.png)

图 11.3: 向 .NET 应用添加 Docker Swarm 编排

这将在解决方案根目录下创建一些文件。Docker Compose 使用的主文件是 docker-compose.yml，其内容将类似于以下内容：

```
version: '3.4'

services:
linuxcontainerexample:
image: ${DOCKER_REGISTRY-}linuxcontainerexample
build:
context: .
dockerfile: LinuxContainerExample/Dockerfile
```

此文件可能包含多个服务，但在前面的示例中，它只包含一个服务。services 部分中的每个服务都有其名称。在前面的示例中，我们的服务名为 **linuxcontainerexample**。

然后，我们提供一些指令来为容器构建镜像或拉取现有镜像。在我们的示例中，我们正在从特定相对路径下的 Dockerfile 构建新镜像。image 字段允许我们设置镜像名称。我们还可以使用环境变量，例如镜像名称中的 `${DOCKER_REGISTRY-}` 值，如前面的示例所示。

现在，要启动分布式应用程序并创建所有所需的容器，我们可以在 YAML 文件所在的目录中运行以下命令：

```
docker-compose up -d
```

在此示例中，我们通过指定 -d 标志以分离模式运行所有容器。但我们也可以通过省略此标志以交互模式运行它们。要停止容器，我们可以执行以下命令：

```
docker-compose down
```

这结束了对基本 Docker Compose 编排的概述。这种编排机制非常有限，仅适用于非常基本的应用程序或临时开发环境。现在，我们将看一下更高级的 Docker Swarm 编排机制。

## 启动 Docker Swarm

与 Docker Compose 类似，Docker Swarm 也随 Docker 一起提供。但作为编排机制，它比 Docker Compose 高级得多。它适用于可扩展分布式应用程序的生产级部署，因为它能够在多台机器上运行，自动在机器之间分发容器，检测并响应硬件故障，并通过复制单个微服务来进行扩展。

Docker Swarm 是一组协调的节点集群，可以表示为物理机或虚拟机。要启动 Docker Swarm，我们需要执行以下命令，该命令将创建一个充当编排器的主节点 VM：

```
docker swarm init
```

此命令的输出将显示加入 Swarm 所需执行的命令。它特定于某个 Swarm 实例，因为需要生成唯一的加入令牌。它将类似于以下内容：

```
docker swarm join --token SWMTKN-1-bj1jtc2l4e4bq5s4q748vt6f1ryx3ghrwe2zxqlcakh7u15x-csqtvb1ydyh7nge5m9wgixu0 192.168.65.3:2377
```

如果我们需要提醒自己该命令是什么，可以在托管 Swarm 的机器上执行以下命令：

```
docker swarm join-token worker
```

一旦我们执行 `docker swarm join` 命令，就可以开始向 Swarm 添加服务。我们还可以指定要为每个服务添加多少个副本。例如，以下命令基于 `basiccontainerapp:1.0` 镜像添加三个容器副本，并将此服务命名为 `basic-service`：

```
docker service create --replicas 3 --name basic-service basiccontainerapp:1.0.0
```

如果我们想查看 Swarm 实例中存在哪些服务，可以执行以下命令：

```
docker service ls
```

此命令的输出应类似于以下内容：

| ID | 名称 | 模式 | 副本 | 镜像 | 端口 |
|---|---|---|---|---|---|
| kgd33x7zae3l | basic-service:replicated | | 3/3 | basiccontainerapp:1.0.0 | |

我们还可以通过执行以下命令删除特定服务的所有实例：

```
docker service rm basic-service
```

如果指定的服务是 Swarm 中唯一存在的服务，则 `docker service ls` 命令的输出应如下所示：

| ID | 名称 | 模式 | 副本 | 镜像 | 端口 |
|---|---|---|---|---|---|

如果我们想从 Swarm 中移除特定节点，可以执行以下命令：

```
docker swarm leave
```

如果我们想解散 Swarm，可以在主节点上执行此命令并添加 `--force` 标志。

Docker Swarm 不是在生产环境中编排 Docker 容器的唯一方式。另一个流行平台是 Kubernetes，我们将在下一节中介绍。

## 使用 Kubernetes 编排应用程序

Kubernetes 是一个流行的容器编排平台，最初由 Google 创建。它比 Docker Swarm 更适合大规模分布式应用程序。这是因为它具有许多额外功能，使该过程变得容易。例如，相关容器组可以组织到所谓的“Pod”中。另外，Helm 图表允许我们基于预定义模式快速构建分布式应用程序。

### 在 Linux 上安装 Kubernetes

在 Linux 机器上，我们可以安装 minikube 工具，它将代表 Kubernetes 服务器的开发版本。如果我们拥有 x64 CPU 架构的机器，命令将如下所示：

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

对于 ARM64 机器，命令将如下所示：

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64
sudo install minikube-linux-arm64 /usr/local/bin/minikube
```

然后，我们需要安装 kubectl 工具，以便与集群交互。在 x64 机器上，下载命令将如下所示。在 AMD 机器上，我们需要将 amd64 部分替换为 amd64：

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

然后，我们需要安装它，可以通过执行以下命令完成：

```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

### 在 Mac 上安装 Kubernetes

Mac OS 也可以在开发环境中使用 minikube 作为 Kubernetes 服务器。对于带有 Intel CPU 芯片的 Mac，下载和安装命令将如下所示：

```
curl -Lo https://storage.googleapis.com/minikube/releases/latest/
minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
```

对于带有 Apple Silicon 芯片的设备，命令将如下所示：

```
curl -Lo https://storage.googleapis.com/minikube/releases/latest/
minikube-darwin-arm64
sudo install minikube-darwin-arm64 /usr/local/bin/minikube
```

然后，我们可以通过执行以下命令下载 kubectl 工具，其中路径中的 amd64 选项用于 Intel 芯片设备版本，arm64 用于 Apple Silicon 版本。

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
```

接下来，我们需要执行以下命令，使 kubectl 在终端中可用：

```
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
sudo chown root: /usr/local/bin/kubectl
```

### 在 Windows 上安装 Kubernetes

在 Windows 上，安装 Kubernetes 最简单的方式是通过 Docker Desktop。我们可以通过右键单击任务栏托盘中的 Docker Desktop 图标，选择“设置”，导航到 Kubernetes 部分，并勾选“启用 Kubernetes”选项，如图 11.4 所示：

![](img/265a42bff2d6586a2228a1507e329219_331_0.png)

图 11.4: 在 Windows 上的 Docker Desktop 中启用 Kubernetes
