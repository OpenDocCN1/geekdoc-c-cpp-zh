

## Zephyr 网络管理 API

为了保证健壮性，嵌入式网络应用需要能够响应网络事件以及其他事件，例如传感器中断事件和用户交互事件。在各种情况下，可能还需要关闭网络接口或启用网络接口。

Zephyr 提供了各种网络管理 API，可供网络应用以及网络层代码本身使用，例如，在 IP 协议栈的任何给定网络层级调用特定的网络例程，或在发生感兴趣的网络事件时接收通知。例如，应用应能够请求在网络接口 IP 地址发生变化时收到通知。对于使用无线接口的应用，可能需要请求对例如 Wi-Fi 网络接口或 BLE 网络接口执行扫描。

符合 Zephyr 仅在应用中包含必要内容的惯例，网络管理 API 实现是模块化且可配置的。与使用静态定义的 API 进行网络管理程序不同，Zephyr 的理念是根据需要通过 NET_MGMT_REGISTER_REQUEST_HANDLER 宏注册定义的过程处理程序。net_mgmt() API 用于调用针对其对应请求的已注册处理程序。

网络管理 API 正在不断演进，应将其视为“进行中的工作。”

## 如何请求定义的过程

网络管理请求采用 net_mgmt(mgmt_request, ...) 的形式，其中 mgmt_request 参数是一个位掩码，指示关注的堆栈层。当涉及 net_if 对象并请求特定管理过程时，过程请求详情将取决于相应网络堆栈中已实现的内容。为了最大限度减少资源使用，net_mgmt() 调用是直接的。

## 监听网络事件

各种网络事件的通知通过注册回调函数并提供一组感兴趣的事件来处理，用于在回调调用上下文中过滤传入事件。net_mgmt_add_event_callback() 函数用于注册回调函数，net_mgmt_del_event_callback() 用于注销回调。Zephyr 还提供 net_mgmt_init_event_callback() 辅助函数用于初始化回调结构。

当发生与回调事件集匹配的事件时，关联的回调函数会随实际事件代码被调用。在合理的情况下，不同事件可以由同一回调函数处理。为了处理误报，回调处理程序函数必须检查事件代码（作为参数传递）是否与其准备处理的特定网络事件相符。

要接收来自多个层的事件，需要注册多个监听器，每个监听的层一个。回调处理程序函数可以在不同层事件之间共享。

以下代码片段以模板风格说明了如何定义和注册回调：

```
#define EVENT_IFACE_SET (NET_EVENT_IF_xxx | NET_EVENT_IF_yyy)
#define EVENT_IPV4_SET (NET_EVENT_IPV4_xxx | NET_EVENT_IPV4_yyy)
struct net_mgmt_event_callback iface_callback;
struct net_mgmt_event_callback ipv4_callback;
void callback_handler(struct net_mgmt_event_callback *cb,
uint32_t mgmt_event, struct net_if *iface)
{
    if (mgmt_event == NET_EVENT_IF_xxx) {
    /* Handle NET_EVENT_IF_xxx */
    } else if (mgmt_event == NET_EVENT_IF_yyy) {
    /* Handle NET_EVENT_IF_yyy */
    } else if (mgmt_event == NET_EVENT_IPV4_xxx) {
    /* Handle NET_EVENT_IPV4_xxx */
    } else if (mgmt_event == NET_EVENT_IPV4_yyy) {
    /* Handle NET_EVENT_IPV4_yyy */
    } else {
    /* Spurious (false positive) invocation. */
    }
}
```

```
void register_cb(void)
{
    net_mgmt_init_event_callback(&iface_callback, callback_handler,
                                 EVENT_IFACE_SET);
    net_mgmt_init_event_callback(&ipv4_callback, callback_handler,
                                 EVENT_IPV4_SET);
    net_mgmt_add_event_callback(&iface_callback);
    net_mgmt_add_event_callback(&ipv4_callback);
}
```

## 如何定义网络管理过程

可通过定义处理程序并将其与关联的 mgmt_request 代码注册，来提供特定于特定堆栈实现的其他管理过程。

管理请求代码根据关注的层在相关位置定义。在 L2 层，部分关注点将放在所使用的技术上。例如，IP 层的管理请求代码将在 include/zephyr/net/net_event.h 头文件中声明，而对于以太网（L2 技术），它将在 include/zephyr/net/ethernet.h 中声明。

处理程序函数的签名将采用以下形式

```
static int some_handler(uint32_t mgmt_event, struct net_if *iface, void *data, size_t len);
```

该处理程序将按照以下模式与关联的 mgmt_request 代码注册：

```
NET_MGMT_REGISTER_REQUEST_HANDLER(<mgmt_request code>, your_handler);
```

然后，新的管理过程可以按以下方式调用：

```
net_mgmt(<mgmt_request code>, ...);
```

## 信号网络事件

特定网络事件使用 net_mgmt_event_notify() 函数并提供网络事件代码来发出信号。事件代码也可以在特定 L2 技术 mgmt 头文件中找到，例如，在监听 802.15.4 L2 事件时，可在 include/zephyr/net/ieee802154_mgmt.h 中找到。

```
typedef int (*net_mgmt_request_handler_t)(uint32_t mgmt_request, struct net_if *iface, void *data, size_t len);
```

其中 mgmt_request 是正在调用处理程序的请求值，iface 是指向 struct net_if 的指针（如果请求旨在绑定到网络接口，否则为 NULL），data 是处理程序将使用的数据的有效指针（否则为 NULL），len 是 data 指向的内存的字节长度。

用户的回调处理程序函数签名定义如下：

```
typedef void (*net_mgmt_event_handler_t)(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface);
```

其中 cb 是拥有此处理程序的 struct net_mgmt_event_callback，mgmt_event 是正在通知的网络事件，iface 是指向该事件所属的 struct net_if 的指针（如果该事件是 iface 事件，否则为 NULL）。

## 网络管理接口函数

Zephyr 的网络管理 API 函数包括事件回调初始化函数、用于添加和删除回调事件的函数、事件通知函数、用于同步或异步等待事件掩码的函数，以及由网络堆栈核心用于初始化网络事件处理的函数。

```
static inline void net_mgmt_init_event_callback(struct net_mgmt_event_callback *cb, net_mgmt_event_handler_t handler, uint32_t mgmt_event_mask)
```

是一个用于初始化 struct net_mgmt_event_callback 的辅助函数。handler 参数接收 cb（有效的应用程序回调结构指针）、handler（有效的处理程序函数指针）和 mgmt_event_mask（处理程序相关事件的掩码）。

void net_mgmt_add_event_callback(struct net_mgmt_event_callback *cb) 是添加用户回调的函数，void net_mgmt_del_event_callback(struct net_mgmt_event_callback *cb) 是删除用户回调的函数。

事件使用以下函数通知：

```
void net_mgmt_event_notify_with_info(uint32_t mgmt_event, struct net_if *iface, const void *info, size_t length)
```

与通知函数相关，如果未定义 CONFIG_NET_MGMT_EVENT_INFO，则 info 和 length 被禁用。

用于同步等待事件的函数是

```
int net_mgmt_event_wait(uint32_t mgmt_event_mask, uint32_t *raised_event, struct net_if **iface, const void **info, size_t *info_length, k_timeout_t timeout)
```

其中 mgmt_event_mask 是要等待的事件掩码，raised_event 是指向 uint32_t 的指针，用于存储引发的事件（如果不关心该信息，可以为 NULL），iface 是指向事件来源接口占位符的指针，info 是在用户希望获取与事件关联的信息的用例中有效的指针（否则为 NULL），info_length 是 info 内存区域的大小（仅当 info 不为 NULL 时有效），timeout 是超时延迟（K_FOREVER 超时表示无限期等待）。返回值为 0 表示成功，否则为负错误代码。如果发生超时，则返回 -ETIMEDOUT。

```
int net_mgmt_event_wait_on_iface(struct net_if *iface, uint32_t mgmt_event_mask, uint32_t *raised_event, const void **info, size_t *info_length, k_timeout_t timeout)
```

