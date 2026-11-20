

- 下一跃点：选择"对等互连"，并选择您之前创建的对等互连连接的名称。

在 Project B 中，执行相同的操作，但使用 Project A 中子网的 IP 范围（即 10.1.0.0/16）和相应的对等互连连接。

配置路由后，两个 VPC 网络中的实例应该能够相互通信。

## 为 VPC 添加防火墙规则

要在 Google Cloud 中为 VPC 添加防火墙规则，请执行以下步骤：

打开 Google Cloud 控制台并选择您的项目。

单击左上角的汉堡菜单，导航至网络 > VPC 网络 > 防火墙规则。

单击"创建防火墙规则"按钮以创建新的防火墙规则。

在"创建防火墙规则"页面中，为防火墙规则提供一个名称。在"目标"部分，选择要应用防火墙规则的网络。

在"源过滤器"部分，选择要应用防火墙规则的源。

在"协议和端口"部分，指定防火墙规则应允许或阻止的协议和端口。

可选地，您可以为匹配防火墙规则的流量指定要采取的操作。

单击"创建"按钮以创建防火墙规则。

创建防火墙规则后，它将应用到所选网络，指定的流量将相应地被允许或阻止。需要注意的是，向 VPC 添加防火墙规则不会自动应用到任何现有 VM，您需要为各个 VM 单独指定防火墙规则。

## 将本地数据与 Google Cloud 连接

### 过程概述

以下是使用 Cloud VPN 将本地数据与 Google Cloud 连接的示例演示：

首先，您需要在 Google Cloud 中创建 VPN 网关。转到 Cloud 控制台中的 VPC 网络页面，然后单击 VPN。接着，单击"创建 VPN 连接"并按照步骤创建 VPN 网关。

创建 VPN 网关后，您需要配置 Cloud VPN 隧道以连接到本地数据中心。转到 Cloud 控制台中的 VPC 网络页面，然后单击 VPN。接着，单击"创建 VPN 隧道"并按照步骤配置隧道。您需要提供诸如本地 VPN 网关的 IP 地址、共享密钥和路由选项等信息。

配置 Cloud VPN 隧道后，您需要配置本地 VPN 网关以连接到 Cloud VPN 网关。这涉及使用与配置 Cloud VPN 隧道时相同的设置来配置 VPN 网关。具体步骤将取决于您使用的 VPN 网关。

配置本地 VPN 网关后，您应该能够在本地数据中心和 Google Cloud 之间建立 VPN 连接。您可以通过在 Cloud 控制台中检查 Cloud VPN 隧道的状态来验证 VPN 是否正常工作。

最后，您可以通过 VPN 隧道路由流量来配置 Google Cloud 中的应用程序以访问本地数据。这涉及在 VPC 网络中配置路由表，以将发往本地网络的流量通过 Cloud VPN 隧道进行路由。

### 创建 Cloud VPN 网关

以下是创建 Cloud VPN 网关的代码片段：

```cpp
#include <google/cloud/compute/v1/compute_client.h>
#include <google/cloud/compute/v1/vpn_gateways.pb.h>
#include <google/cloud/status_or.h>
namespace gce = google::cloud::compute::v1;
google::cloud::StatusOr<gce::VpnGateway> CreateVpnGateway(
    gce::ComputeClient client, std::string const& project_id,
    std::string const& region, std::string const& name,
    std::string const& network_uri) {
    gce::InsertVpnGatewayRequest request;
    request.set_parent("projects/" + project_id + "/regions/" + region);
    gce::VpnGateway vpn_gateway;
    vpn_gateway.set_name(name);
    vpn_gateway.mutable_labels()->insert({"key", "value"});
    vpn_gateway.mutable_vpc_network()->set_self_link(network_uri);
    *request.mutable_vpn_gateway() = std::move(vpn_gateway);
    return client.InsertVpnGateway(request);
}
```

### 创建 Cloud VPN 隧道

以下是创建 Cloud VPN 隧道的代码片段：

```cpp
google::cloud::StatusOr<gce::VpnTunnel> CreateVpnTunnel(
    gce::ComputeClient client, std::string const& project_id,
    std::string const& region, std::string const& name,
    std::string const& peer_gateway_ip, std::string const& shared_secret,
    std::string const& vpn_gateway_uri,
    std::string const& peer_gateway_interface,
    std::string const& peer_gateway_route) {
    gce::InsertVpnTunnelRequest request;
    request.set_parent("projects/" + project_id + "/regions/" + region);
    gce::VpnTunnel vpn_tunnel;
    vpn_tunnel.set_name(name);
    vpn_tunnel.mutable_shared_secret()->set_value(shared_secret);
    vpn_tunnel.mutable_vpn_gateway()->set_self_link(vpn_gateway_uri);
    vpn_tunnel.mutable_peer_ip()->set_ip_address(peer_gateway_ip);
    vpn_tunnel.mutable
}
```

## 执行可观测性

要在 Google Cloud 中分析日志并实现可观测性，可以使用 Google Cloud 的日志记录和监控服务 Stackdriver。

### 设置 Stackdriver

设置 Stackdriver 并开始分析日志的步骤如下：

首先，导航到 Google Cloud 控制台并选择您的项目。

然后，单击左上角的"导航菜单"按钮，并在"工具"部分下选择"日志记录"。

进入日志记录部分后，您可以查看 Compute Engine、Kubernetes Engine 和 App Engine 等各种服务的日志。

要获得更多洞察和分析，您可以创建基于日志的指标。这些指标可用于触发警报或生成图表和仪表板。

要创建基于日志的指标，请单击"创建指标"按钮，为指标提供名称和描述，并定义过滤表达式。

创建指标后，您可以在"指标资源管理器"选项卡下查看它。

您还可以通过导航到 Stackdriver 控制台中的"警报"部分，基于这些指标设置警报。

要创建警报，请单击"创建策略"按钮，为警报策略提供名称和描述，选择触发警报的条件（可能基于指标、日志或正常运行时间检查），并配置通知设置。

您还可以在 Stackdriver 控制台中设置仪表板来监控您的服务和基础架构。仪表板可以包含各种类型数据的小部件，例如图表、曲线图和日志。

要创建仪表板，请单击 Stackdriver 控制台中的"仪表板"选项卡，然后单击"创建仪表板"按钮。为仪表板提供名称和描述，然后通过选择适当的指标、日志或其他数据源向其中添加小部件。

创建仪表板后，您可以通过提供链接将其与其他团队成员或利益相关者共享。

按照这些步骤，您可以在 Google Cloud 中设置 Stackdriver 用于日志记录和监控，并使用它来实现可观测性和分析日志。

## Google Cloud 负载均衡器

### 概述

负载均衡器是现代云计算环境中的关键组件。它们有助于将网络流量均匀地分布到多个服务器上，从而提高应用程序的可用性和响应能力。Google Cloud Platform (GCP) 提供了多种负载均衡器选项，可用于将流量分发到部署在 Compute Engine 实例、Kubernetes Engine 集群和其他托管服务上的应用程序和服务。

### 设置负载均衡器

要在 GCP 中设置负载均衡器，请按照以下步骤操作：

### 选择负载均衡器类型

GCP 提供四种类型的负载均衡器 - HTTP(S) 负载均衡器、TCP/SSL 负载均衡器、内部负载均衡器和网络负载均衡器。选择最适合您用例的一种。

### 配置负载均衡器

选择负载均衡器类型后，您需要对其进行配置。这包括设置后端实例、运行状况检查、负载均衡策略和 SSL 证书（如果适用）。您可以使用 GCP 控制台、Cloud SDK 或 REST API 来配置负载均衡器。

### 测试负载均衡器

配置负载均衡器后，测试它以确保其按预期工作非常重要。您可以使用 curl、ab 或 siege 等工具在不同条件下测试负载均衡器的行为。

### 监控和管理负载均衡器

负载均衡器启动并运行后，监控其性能并有效管理它非常重要。GCP 提供了多种用于监控负载均衡器的工具，包括 Stackdriver 日志记录和监控。

