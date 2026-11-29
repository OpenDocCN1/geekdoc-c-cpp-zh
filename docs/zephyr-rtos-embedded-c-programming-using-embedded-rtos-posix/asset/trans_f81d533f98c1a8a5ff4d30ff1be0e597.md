

```
[00:01:19.815,000] <inf> net_echo_server_sample: Waiting for
TCP connection on port 4242 (IPv4)...
[00:01:19.816,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.833,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.841,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.848,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.853,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.858,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.864,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.869,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.874,000] <dbg> net_echo_server_sample: handle_data:
TCP (IPv4): Received and replied with 21 bytes
[00:01:19.884,000] <inf> net_echo_server_sample: TCP (IPv4):
Connection closed
uart:~$
```

## 摘要

本章概述了用于实现和配置基本TCP/IP应用程序（包括UDP和TCP）的数据结构和API。仔细讲解了如何实现多线程TCP服务器应用程序的示例。此外，还介绍了Zephyr提供的基本命令行界面。

## 参考文献

- 1. https://docs.zephyrproject.org/latest/connectivity/networking/api/index.html
- 2. zephyr/samples/net/sockets/echo_server/src
- 3. zephyr/samples/net/sockets/echo_server/prj.cnf
- 4. https://docs.zephyrproject.org/latest/services/shell/index.html

## 总体了解并使用设备树，特别是SPI和I2C

开发涉及自定义开发板的应用程序，或向现有开发板添加I2C或SPI等外设时，需要了解Zephyr设备树及其在应用程序开发中的使用方法。

Zephyr中使用的设备树概念起源于Linux，其主要目的是提供一种描述不可发现硬件的方法，即通过I2C、SPI、UART和GPIO等不可发现协议连接的硬件。控制硬件的内核需要知道连接了哪些设备以及如何与这些附加设备进行通信。

在引入设备树方法之前，此类设备的信息必须硬编码在源代码中。设备树方法本身起源于Sun Microsystems OpenBoot框架，该框架后来被纳入IEEE Open Firmware标准。在Zephyr应用程序开发的背景下，设备树框架提供了一种以Zephyr设备驱动程序模型可使用的格式描述硬件的方法。

使用设备树涉及设备树语法以及设备树架构语法，后者可用于描述不同类型设备的结构和语法细节。还有用于解析和处理设备树信息的工具，以及用于将特定设备树部分与相应架构定义进行检查的工具。在Zephyr中，与项目关联的设备树是通过包含各种设备树组件构建而成的，这些组件随后被处理以生成头文件，进而用于创建应用程序本身使用的设备驱动程序实例。

## 应用程序开发的固件开发方面

在专用且资源受限的嵌入式系统上运行的应用程序开发，通常比在PC或服务器机器上运行的Windows、Linux和Mac OS X应用程序开发，需要对底层硬件有更深入的理解。

需要考虑的固件设计问题包括，例如，决定使用哪种硬件来控制特定设备、使用涉及的硬件设备的设备驱动程序的详细信息、实现支持所涉及硬件所需的代码，以及了解硬件如何与应用程序代码交互。

Zephyr实现设备驱动程序的方法涉及将驱动程序分类为各种类型的驱动程序。给定类型的驱动程序与通用API（应用程序编程接口）相关联。Zephyr定义了设备模型以及配置应用程序中使用的驱动程序的机制。

Zephyr设备模型为配置系统的一部分驱动程序提供了一致的设备模型。设备模型负责初始化系统中配置的所有驱动程序。API可以被视为相应设备类型的接口函数集合，给定类型设备的实例由struct device类型的变量定义，其结构如下：

```
struct device {
    const char *name;
    const void *config;
    const void *api;
    void * const data;
};
```

在这个结构中，config成员指向一个内存区域，该区域保存构建时设置的只读设备配置数据。配置数据包括设备的基内存映射IO地址和与设备关联的IRQ线路号等内容。data元素指向驱动程序在运行时使用的内存区域，可能包含引用计数、信号量和驱动程序所需的暂存缓冲区等对象。api元素指向定义驱动程序实际行为的函数指针集合。通常该元素是只读的，并在构建时填充指向实际API方法的指针。

给定设备中的不同固件组件可以被视为子系统的集合。通常，应用程序中使用的驱动程序将实现（使用）针对该类型设备的设备无关子系统特定API。这意味着当应用程序使用设备实例时，不需要知道所涉及的各种API函数的内部实现细节。这种方法在很大程度上简化了将应用程序从一种架构移植到另一种架构的任务。

以下代码片段说明了这种方法：

```
typedef int (*subsys_api_func1)(const struct device *dev,
	int param1, int param2);
typedef void (*subsys_api_func2)(const struct device *dev, void
	*pparam);
struct subsystem_api {
	subsys_api_func1 do_it;
	subsys_api_func2 do_other;
};
static inline int subsys_do_this(const struct device *dev, int
	param1, int param2)
{
	struct subsystem_api *api;
	api = (struct subsystem_api *)dev->api;
	return api->do_it(dev, param1, param2);
}
static inline void subsys_do_other(const struct device *dev,
	void *pparam)
{
	struct subsystem_api *api;
	api = (struct subsystem_api *)dev->api;
	api->do_other(dev, pparam);
}
```

特定子系统的实际API将由实现实际API函数的代码来实现。相应的函数指针值将用于初始化API的函数指针集合数据结构。在先前所示的代码片段中，假设实际驱动程序函数定义如下：

```
static int real_driver_do_it(const struct device *dev, int
param1, int param2)
{
    ...
}

static void real_driver_do_other(const struct device *dev, void
**pparam)
{
    ...
}
```

然后API的函数指针集合可以按如下方式初始化：

```
static struct subsystem_api real_driver_api_funcs = {
    .do_it = real_driver_do_it,
    .do_other = real_driver_do_other,
};
```

实现设备驱动程序是必须通过经验和研究实际设备驱动程序实现来学习的。Zephyr中设备驱动程序实现的一个更高级方面包括实现设备特定扩展，例如，特定驱动程序可以转换为驱动程序子系统（如GPIO子系统）的实例，但提供无法通过标准API公开的附加功能。另一个高级主题是存在设备子系统的多个实例，其中实例在它们的

