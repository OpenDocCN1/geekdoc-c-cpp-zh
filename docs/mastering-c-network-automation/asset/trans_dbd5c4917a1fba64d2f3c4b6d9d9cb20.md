
为实例创建置放群组：当实例位于同一置放群组中时，EFA 提供最佳性能。您可以使用以下命令创建置放群组：

```
aws ec2 create-placement-group --group-name <group_name> --strategy cluster
```

使用 EFA 接口启动实例：您可以使用 AWS 管理控制台、AWS CLI 或 API 调用启动带有 EFA 接口的实例。启动实例时，选择您在第 5 步中创建的置放群组并启用 EFA 接口。

一旦为您的 VPC 配置了 EFA，您就可以使用它来提高 HPC 工作负载的性能。

## 使用私有地址连接 AWS 服务

### 过程概览

以下是使用私有地址连接 AWS 公共服务的示例演示：

- 创建带有公有子网和私有子网的 Amazon VPC。
- 在私有子网中启动 EC2 实例。
- 在公有子网中启动一个 EC2 实例并安装 Squid 或 HAProxy 等代理服务器。
- 配置代理服务器将流量转发到私有子网。
- 在私有子网中，配置安全组以允许来自代理服务器的入站流量。
- 在公有子网中启动另一个 EC2 实例，并尝试使用其私有 IP 地址连接到私有子网实例。
- 配置实例以使用代理服务器作为其网关。
- 测试到私有子网实例的连通性。

### 使用 Squid 代理服务器

以下是您可以使用的 Squid 代理服务器配置文件 (/etc/squid/squid.conf) 示例：

```
# Port number to listen on
http_port 3128
# Define the ACL for the private subnet
acl private_subnet src 10.0.1.0/24
# Allow traffic from the private subnet
http_access allow private_subnet
# Disable caching
cache deny all
```

在上述示例程序中，私有子网 IP 范围是 10.0.1.0/24。您可以将其更改为与您自己的 VPC 私有子网 IP 范围匹配。

配置代理服务器后，您可以在公有子网中启动一个 EC2 实例，并尝试使用其私有 IP 地址连接到私有子网实例。请确保私有子网实例的安全组允许来自代理服务器在端口 3128 上的入站流量。

要将公有子网中的 EC2 实例配置为使用代理服务器作为其网关，您可以将 HTTP_PROXY 环境变量设置为代理服务器的 IP 地址和端口号：

```
export HTTP_PROXY=http://<proxy_server_ip>:3128
```

设置 HTTP_PROXY 环境变量后，您可以测试到私有子网实例的连通性：

```
ping <private_subnet_instance_private_ip>
```

这应显示与私有子网实例的成功连接。

总结，使用私有地址连接 AWS 公共服务涉及在公有子网中设置代理服务器以将流量转发到私有子网，配置私有子网实例的安全组以允许来自代理服务器的入站流量，以及将公有子网中的 EC2 实例配置为使用代理服务器作为其网关。

## Amazon 弹性负载均衡

Amazon 弹性负载均衡 (ELB) 是一项服务，可自动将入站流量分发到一个或多个可用区中的多个目标（例如 Amazon EC2 实例、容器和 IP 地址）。ELB 提供负载均衡和 SSL 终止功能，可提高应用程序的可用性和可扩展性。

### AWS ELB 的类型

AWS 提供三种类型的弹性负载均衡：

应用程序负载均衡器 (ALB)：用于 HTTP 和 HTTPS 流量，并在应用层提供高级路由功能。

网络负载均衡器 (NLB)：用于 TCP、UDP 和 TLS 流量，并为您的应用程序提供超低延迟性能和静态 IP 地址。

经典负载均衡器 (CLB)：用于 HTTP、HTTPS、TCP 和 SSL 流量，并跨多个 Amazon EC2 实例提供基本负载均衡。

### 使用 AWS ELB

要使用 Amazon 弹性负载均衡，您可以执行以下步骤：

#### 创建负载均衡器

您可以使用 AWS 管理控制台、AWS CLI 或 SDK 创建负载均衡器。您需要指定要创建的负载均衡器类型、其监听器以及用于路由流量的后端目标。

#### 配置后端目标

您可以将 EC2 实例或 IP 地址等后端目标添加到负载均衡器。这些目标将接收来自负载均衡器的流量，您可以配置它们的运行状况检查以确保它们可用于提供流量。

#### 配置监听器

您可以在负载均衡器上配置监听器以接收来自客户端的流量。监听器指定协议、端口以及一组用于路由入站流量的规则。可选地，您可以向监听器添加 SSL/TLS 证书以保护应用程序流量。

#### 更新 DNS 记录

创建负载均衡器后，您需要更新 DNS 记录以指向负载均衡器的 DNS 名称。

### 使用 AWS CLI 创建应用程序负载均衡器

#### 创建 VPC 和子网

```
aws ec2 create-vpc --cidr-block 10.0.0.0/16
aws ec2 create-subnet --vpc-id <vpc-id> --cidr-block 10.0.1.0/24 --availability-zone us-west-2a
aws ec2 create-subnet --vpc-id <vpc-id> --cidr-block 10.0.2.0/24 --availability-zone us-west-2b
```

#### 创建目标组

```
aws elbv2 create-target-group --name my-target-group --protocol HTTP --port 80 --vpc-id <vpc-id>
```

#### 创建安全组

```
aws ec2 create-security-group --group-name my-security-group --description "My security group" --vpc-id <vpc-id>
```

#### 创建监听器

```
aws elbv2 create-listener --load-balancer-arn <load-balancer-arn>
--protocol HTTP --port 80 --default-actions
Type=forward,TargetGroupArn=<target-group-arn>
```

#### 将目标注册到目标组

```
aws elbv2 register-targets --target-group-arn <target-group-arn> --targets Id=<instance-id-1>,Port=80 Id=<instance-id-2>,Port=80
```

#### 创建负载均衡器

```
aws elbv2 create-load-balancer --name my-load-balancer --subnets <subnet-id-1> <subnet-id-2> --security-groups <security-group-id> --type application
```

然后将目标组与负载均衡器关联。

在 AWS 中创建弹性负载均衡器 (ELB) 后，需要执行以下几个步骤：

#### 配置监听器

为负载均衡器设置监听器，以指定负载均衡器应监听的协议和端口。

#### 注册目标

将 EC2 实例或 IP 地址添加到与监听器关联的目标组。

#### 配置运行状况检查

设置运行状况检查以监控已注册目标的运行状况。ELB 会定期检查每个目标的运行状况，并仅将流量导向运行正常的目标。

#### 添加域名

如果要将域名与负载均衡器关联，可以创建一条 Route 53 记录，将您的域名映射到负载均衡器的 DNS 名称。

#### 配置安全组

配置与负载均衡器关联的安全组以控制入站和出站流量。

#### 测试负载均衡器

设置负载均衡器后，对其进行测试以确保它正在将流量导向已注册的目标。

## 设置 AWS CLI

AWS CLI（命令行界面）是一款工具，使用户能够通过终端或命令提示符与 AWS 服务进行交互。它适用于 Windows、Mac 和 Linux 操作系统。

设置 AWS CLI 的步骤如下：

### 安装 Python

AWS CLI 是用 Python 构建的，需要安装 Python 2.7.x 或 3.4.x 或更高版本。您可以从官方 Python 网站下载并安装 Python。

### 安装 Pip

Pip 是 Python 的包安装程序。您可以下载 get-pip.py 文件并使用 Python 运行它来安装 pip。

### 安装 AWS CLI

安装 Python 和 pip 后，您可以运行以下命令安装 AWS CLI：

```
pip install awscli --upgrade --user
```

这将安装最新版本的 AWS CLI。

### 验证安装

安装完成后，您可以运行以下命令进行验证：

```
aws --version
```

这应显示您刚刚安装的 AWS CLI 版本号。

### 配置 AWS CLI
