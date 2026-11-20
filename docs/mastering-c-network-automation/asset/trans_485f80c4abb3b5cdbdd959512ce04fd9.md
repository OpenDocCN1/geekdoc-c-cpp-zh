

在按上述内容运行 "docker build" 和 "docker run" 命令后，您应该在控制台中看到打印出 "Hello, world!"。这表明 Docker 容器已成功配置为 C++，且应用程序正在正确运行。

总之，要在 C++ 中安装和配置 Docker，您需要先在系统上安装 Docker，创建包含必要配置设置的 Dockerfile，构建 Docker 镜像，然后运行容器以执行应用程序。按照这些步骤，您可以轻松为 C++ 应用程序设置 Docker 环境，并享受容器化带来的优势，例如可移植性、可扩展性和隔离性。

## 构建 Docker 镜像

Docker 镜像是 Docker 中容器的构建块。它们包含容器化应用程序的所有必要组件，包括代码、运行时、系统工具、库和设置。Docker 镜像是使用 Dockerfile 创建的，Dockerfile 是一个包含构建镜像指令的文本文件。

要为 C++ 应用程序构建 Docker 镜像，需要遵循以下步骤：

### 创建 Dockerfile

首先需要创建一个包含构建 Docker 镜像指令的 Dockerfile。Dockerfile 应位于 C++ 应用程序的根目录中。以下是 C++ 应用程序的示例 Dockerfile：

```
FROM ubuntu:latest
RUN apt-get update && \
apt-get install -y g++ && \
apt-get clean
COPY . /app
WORKDIR /app
RUN g++ -o app main.cpp
CMD ["./app"]
```

此 Dockerfile 以最新的 Ubuntu 镜像开始，安装 g++ 编译器，将 C++ 应用程序代码复制到 /app 目录，使用 g++ 编译代码，并设置运行已编译应用程序的命令。

### 构建 Docker 镜像

创建 Dockerfile 后，可以使用 docker build 命令构建 Docker 镜像。需要在与 Dockerfile 相同的目录中运行此命令。

```
docker build -t my-cpp-app .
```

此命令使用当前目录中的 Dockerfile 构建 Docker 镜像，并将其标记为 "my-cpp-app"。

### 运行 Docker 容器

构建 Docker 镜像后，可以使用 docker run 命令运行 Docker 容器。

```
docker run my-cpp-app
```

此命令使用我们之前构建的 "my-cpp-app" 镜像运行 Docker 容器。

注意：在运行 Docker 容器之前，请确保已在系统上安装 Docker 并且它正在正常运行。

总之，要为 C++ 应用程序构建 Docker 镜像，需要创建包含必要指令的 Dockerfile，使用 docker build 命令构建镜像，并使用 docker run 命令运行容器。

## 运行容器

在 Docker 中运行容器是指在 Docker 主机上将 Docker 镜像作为容器启动一个实例。容器启动后，它在具有自己的文件系统、网络和资源的隔离环境中运行，并且可以轻松停止、启动或销毁。

以下是使用 Docker 运行容器的实际演示：

首先，需要从注册表中拉取 Docker 镜像。为此次演示，我们将使用官方 nginx 镜像。打开终端并运行以下命令：

```
docker pull nginx
```

此命令将从 Docker Hub 注册表下载最新的 nginx 镜像。

下载镜像后，可以使用以下命令将其作为容器运行：

```
docker run -d -p 80:80 nginx
```

此命令将以分离模式（-d）启动容器，并进行端口映射（-p），将容器的端口 80 映射到主机的端口 80。我们还指定了要运行的 nginx 镜像。

要检查容器是否在运行，可以运行以下命令：

```
docker ps
```

此命令将列出所有正在运行的容器。您应该能看到列出的 nginx 容器，以及其容器 ID、镜像名称和其他详细信息。

现在容器已运行，可以通过打开 Web 浏览器并导航到 http://localhost 来访问它。您应该能看到显示的默认 nginx 页面。

要停止容器，可以使用以下命令：

```
docker stop <container-id>
```

将 <container-id> 替换为 docker ps 命令中列出的 nginx 容器的 ID。

要删除容器，请使用以下命令：

```
docker rm <container-id>
```

将 <container-id> 替换为 docker ps -a 命令中列出的 nginx 容器的 ID。

-a 选项列出所有容器，包括已停止的容器。

按照这些步骤，我们可以轻松运行 Docker 容器并在隔离环境中测试应用程序。

## 自动化运行容器

自动化容器运行涉及创建可执行的脚本，以自动启动和停止容器。这可以使用各种工具和脚本语言实现，包括 C++。

要使用 C++ 自动化容器运行，可以使用 Docker SDK for C++。Docker SDK for C++ 是一个库，为与 Docker Engine API 交互提供 C++ 接口。

以下是使用 C++ 自动化容器运行的步骤：

### 安装 Docker SDK for C++

可以通过从官方 GitHub 仓库下载源代码并在系统上构建它来安装 Docker SDK for C++。

### 在 C++ 项目中包含 Docker SDK

安装 Docker SDK for C++ 后，需要包含适当的头文件并将库链接到 C++ 项目中。

### 编写用于启动和停止容器的 C++ 代码

可以使用 Docker SDK for C++ 编写启动和停止容器的 C++ 代码。以下是使用 Docker SDK for C++ 启动容器的示例代码片段：

```
#include <iostream>
#include <chrono>
#include <thread>
#include <docker.hpp>
int main()
{
    docker::Docker docker;
    // Create a container configuration
    docker::ContainerConfig config;
config.Image = "nginx";
config.Name = "my-nginx-container";
config.PortBindings["80/tcp"].push_back({"0.0.0.0", 8080});
// Create the container
docker::Container container = docker.createContainer(config);
// Start the container
container.start();
// Wait for the container to start up
std::cout << "Waiting for container to start up...\n";
std::this_thread::sleep_for(std::chrono::seconds(5));
// Stop the container
container.stop();
return 0;
}
```

此代码片段基于 Nginx 镜像创建 Docker 容器，将端口 80 绑定到主机上的端口 8080，启动容器，等待其启动，然后停止容器。

### 构建和运行 C++ 项目

编写用于启动和停止容器的 C++ 代码后，需要构建 C++ 项目并运行可执行文件，以自动启动和停止容器。

因此，使用 C++ 自动化容器运行涉及使用 Docker SDK for C++ 编写启动和停止容器的 C++ 代码，然后构建和运行 C++ 项目以自动启动和停止容器。

## 管理容器网络

管理容器网络是容器编排的重要方面，因为它允许容器相互通信以及与其他网络通信。Docker 提供了多种管理容器网络的选项。

### 默认网络

默认情况下，Docker 为容器创建一个桥接网络以供连接。此网络允许容器相互通信以及与主机系统通信。要在此网络上创建新容器，只需在运行容器时指定 --network 标志即可。

### 自定义网络

Docker 还允许创建自定义网络，可用于将容器彼此隔离以及与主机系统隔离。可以使用 docker network create 命令创建自定义网络。

例如，要创建名为 my_network 的自定义网络，请运行以下命令：

```
$ docker network create my_network
```

创建网络后，可以在运行容器时使用 --network 标志将容器连接到该网络。

### 外部网络

Docker 还提供将容器连接到外部网络（例如物理网络接口或虚拟专用网络 (VPN)）的选项。要将容器连接到外部网络，请使用适当的工具创建网络，然后使用 --network 标志将容器连接到该网络。

例如，要将容器连接到名为 my_external_network 的外部网络，请运行以下命令：

