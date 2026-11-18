

![](img/207b1156b3e1975e9436d1783250becc_1780_0.png)

图 5. 扩展 SOA 架构的实现

客户端向扩展注册表发送服务请求。服务注册表随后根据请求的属性（如类型、名称等）调用服务类别生成服务列表，并将请求分发给服务列表上的服务提供者。当服务提供者收到请求时，将执行服务匹配以确定它们是否能满足请求。

如果匹配成功，服务提供者将向客户端发送包含服务提供者信息的 providerServiceInfo()。当客户端收到 providerServiceInfo() 时，将评估哪个服务提供者的匹配得分最高，并绑定该服务提供者。

### 3.4 数据包格式

在 SOA 中，服务注册表必须能够识别 WSDL 中文档化的格式，包括 RPC/encoded、RPC/literal、Document/encoded、Document/literal，处理这些各种格式可能会增加服务注册表的负载。

为解决上述问题，我们提出了一种基于 XMPP 协议的统一通信格式，用于服务注册表与服务请求者之间的通信，该格式可用于简化扩展 SOA 架构中的注册过程。

## 4 实现

在本节中，我们将详细介绍图 5 所示的拟议扩展 SOA 架构的实现。

```
private PacketInterceptor pktInterceptor = null;

private InterceptorManager icpManager = InterceptorManager.getInstance();

@Override
public void initializePlugin(PluginManager manager, File pluginDirectory) {
    System.out.println("String ChatInterceptor plugin.");
    pktInterceptor = new ChatInterceptor();
    icpManager.addInterceptor(pktInterceptor);
}

@Override
public void destroyPlugin() {
    System.out.println("Unloading ChatInterceptor plugin.");
    pktInterceptor = null;
    icpManager.removeInterceptor(pktInterceptor);
}
```

图 6. 插件初始化

```
ChatManager chatManager = connection.getChatManager();
chatManager.addChatListener(new ChatMessageListener(){
    public void chatCreated(Chat chat, boolean arg1) {
        chat.addMessageListener(new MessageListener(){
            public void processMessage(Chat chat, Message arg1) {
                if(arg1.getType() == Message.Type.chat){
                }
            }
        });
    }
});
```

图 7. MessageListener

### 4.1 服务注册表

我们选择使用 Openfire 服务器来实现服务注册表，并使用 MYSQL 作为服务注册表数据库。Openfire 服务器是一个开源的实时协作（RTC）服务器。Openfire 服务器提供 Web 界面来管理服务器，还提供插件系统，允许用户安装自己的插件。图 6 显示了如何在 Openfire 服务器上运行插件。

为了充当服务注册表，使用 Openfire 服务器提供的插件系统开发了三种类型的插件。第一个是消息拦截器（Message Interceptor），它拦截所有发送到 Openfire 服务器的数据包，并调用其他插件（如服务类别和查询传输）来处理传入的消息。第二个是服务类别（Service Category），它接受传入的服务注册消息，并根据 WSDL 中文档化的信息对服务进行分类。最后一个是查询传输（Query Transfer），它接受服务请求，并将其转发给服务类别生成的服务列表上的服务提供者，以进行服务匹配。

| | 计算机1 | 计算机2 | 计算机3 |
|---|---|---|---|
| CPU | AMD PhenomII X6 1045T 处理器 2.70GHz | Intel Core i7 CPU 870 2.93GHz | Intel Core i7 CPU 870 2.93GHz |
| 内存 | 8GB DDR2 | 6GB DDR2 | 4GB DDR2 |
| 操作系统 | Windows Win7 64位 | Windows Win7 64位 | Windows Win7 32位 |

图 8. 实验配置

### 4.2 客户端

在客户端，我们采用 Smack API 来实现客户端与服务注册表之间的通信。Smack API 也是开源软件，可以修改以适应我们的用途。基于 Smack API 构建了一个 MessageListener，用于在客户端组件中发送和接收消息。当 MessageListener 收到数据包时，它会分析数据包并根据数据包类型做出反应，例如调用服务。图 7 显示了 MessageListener 的一个片段。

### 4.3 服务提供者

服务提供者在服务注册表中注册其可提供的服务。服务提供者需要向服务注册表提供服务信息，其中包括操作名称、绑定地址、范围等。当服务提供者收到服务匹配请求时，将执行服务匹配，该匹配可能基于语义或语法。在实现中，我们使用关键字搜索进行演示。但是，如果有人希望提高服务匹配精度，可以在所提议的架构中采用自己开发的匹配算法。如果服务匹配结果为正，服务提供者将向客户端发送服务调用信息以供服务执行。

### 4.4 实验结果

在实验中，我们构建了两种架构：基于 XMPP 的 SOA 和扩展 SOA。图 8 显示了实验中的硬件规格。计算机1 是基于 Openfire 服务器构建的扩展注册表，计算机2 是客户端，计算机3 扮演服务提供者的角色。使用两个指标（CPU 使用率和响应时间）来比较原始 SOA 与所提议的扩展 SOA 之间的差异。结果如图 9 和 10 所示，表明扩展 SOA 的 CPU 负载比原始 SOA 更低，响应时间更短，并减少了诸如 UDDI 之类服务注册表的负载。

![](img/207b1156b3e1975e9436d1783250becc_1783_0.png)

图 9. 响应时间

## 5 结论与未来工作

在本文中，我们提出了一种扩展架构，以解决 SOA 中服务注册表的负载问题。所提议的架构将服务匹配任务从服务注册表转移到服务提供者，从而有助于降低服务注册表的负载。此外，还提出了一种基于 XMPP 的服务注册表与服务提供者之间的统一通信格式，以提高扩展架构的性能并降低服务注册表负载。然而，原始 SOA 和扩展 SOA 下组件之间的通信仍在研究中。我们的未来研究计划包括：(1) 建立一种机制，使两种不同 SOA 架构下的组件能够相互通信；以及 (2) 开发一组 API，帮助开发人员更轻松地开发具有服务匹配能力的服务提供者。

## 致谢

本研究由台湾科学技术部赞助。(MOST 103-2221-E-142-004)。

## 参考文献

- 1. Banerjee, S., Basu, S., Garg, S., Garg, S., Lee, J.J., Mullan, P., Sharma, P.: 基于 UDDI 的可扩展网格服务发现. 在: 第 3 届网格计算中间件国际研讨会论文集. 第 1–6 页. ACM (2005)
- 2. Bhakti, M.A.C., Abdullah, A.B.: 面向自组织服务导向架构. 在: 智能系统与工业应用创新技术, 2009. CITISIA 2009. 第 458–461 页. IEEE (2009)
- 3. Bjorkqvist, M., Chen, L.Y., Binder, W.: 组合执行引擎中动态服务绑定的负载均衡. 在: 2010 年 IEEE 亚太服务计算会议 (APSCC). 第 67–74 页. IEEE (2010)
- 4. Cao, J., Zhao, H., Li, M.: 分布式服务进程引擎的基于模糊规则的负载均衡模型. 在: 网格与普适计算研讨会, 2008. GPC Workshops' 08. 第 3 届国际会议. 第 9–14 页. IEEE (2008)
- 5. Cao, J., Sun, Y., Wang, X., Das, S.K.: 使用移动代理在分布式 Web 服务器上进行可扩展负载均衡. 并行与分布式计算杂志 63(10), 996–1005 (2003)
- 6. Erl, T.: 面向服务架构 (SOA): 概念、技术与设计 (2005)
- 7. Mondéjar, R., García, P., Pairó, C.: 面向去中心化 P2P Web 服务导向架构 (2006)
- 8. Nakai, A.M., Madeira, E., Buzato, L.E.: 使用有限重定向率的互联网分布式服务负载均衡. 在: 可靠性计算 (LADC), 2011 年第 5 届拉丁美洲研讨会. 第 156–165 页. IEEE (2011)
- 9. Newcomer, E., Lomow, G.: 使用 Web 服务理解 SOA (独立技术指南). Addison-Wesley Professional (2004)
- 10. Randles, M., Lamb, D., Taleb-Bendiab, A.: 受蜜蜂觅食启发的负载均衡实验. 在: 电子系统工程发展 (DESE), 2009 年第二届国际会议. 第 240–247 页. IEEE (2009)
- 11. Saint-Andre, P.: 可扩展消息和存在协议 (XMPP): 即时消息和存在 (2011)

![](img/207b1156b3e1975e9436d1783250becc_1784_0.png)

图 10. CPU 使用率

