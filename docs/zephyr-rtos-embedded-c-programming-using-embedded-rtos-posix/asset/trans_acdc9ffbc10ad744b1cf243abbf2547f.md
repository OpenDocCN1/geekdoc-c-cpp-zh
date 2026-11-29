
## 第 3 章 ZEPHYR RTOS 应用程序开发环境和 ZEPHYR 应用程序构建原理

要获取设备级结构体，需要提供正确的节点标识符。Zephyr 框架为此目的提供了一些便捷宏，包括以下内容：

- 使用节点标签的宏，例如 #define MY_SERIAL DT_NODELABEL(serial0)
- 使用别名的宏，例如 #define MY_SERIAL DT_ALIAS(my_serial)
- 使用路径的宏，例如 #define MY_SERIAL DT_PATH(soc, serial_40002000)

Zephyr 框架提供了各种宏，可以传入节点标识符，并展开为返回指向相应 struct device 的指针的代码，例如：

```
const struct device *const uart_dev = DEVICE_DT_GET(MY_SERIAL);
if (!device_is_ready(uart_dev)) {
/* Not ready, do not use */
return -ENODEV;
}
```

DEVICE_DT_GET() 的其他变体包括 DEVICE_DT_GET_OR_NULL()、DEVICE_DT_GET_ONE() 或 DEVICE_DT_GET_ANY()

为了可移植性，Zephyr 尽可能使用通用设备驱动模型。在 nRF Connect SDK 中（与 Zephyr SDK 类似），驱动程序实现与其 API 解耦，这样可以替换一个低级驱动程序实现并用另一个替换，而无需修改在这两种情况下都使用相同通用 API 的应用程序代码。

Zephyr 使用的通用 API 方法从 Linux 借鉴了许多思想，例如字符设备驱动模型，其原理以改编形式在 Zephyr 中使用。

### 图 3-22. Zephyr 设备驱动程序架构

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_118_0.png)

在 Zephyr 中，有几种设备驱动程序类型。它们都具有类似的结构来访问设备类型实例的属性和方法。该结构由一组指针组成：指向设备名称字符串的指针、指向包含配置详细信息的结构的指针，以及指向包含定义设备行为的函数指针表的结构和指向数据的指针。实际驱动程序代码功能由 API 函数指针指向的函数提供。

在应用程序中，设备是通过指向 const struct device 实例的指针（句柄）来访问的。该指针使用宏 DEVICE_DT_GET(<node_id>) 初始化，该宏将 devicetree 节点标识符作为参数。如果设备未由驱动程序分配，DEVICE_DT_GET() 将在构建时失败，例如，devicetree 中没有此类设备的条目（即，该设备不存在于 devicetree 中）或 devicetree 中该设备的设备状态为禁用状态。链接时将检测到此失败，并出现类似于 undefined reference to __device_dts_ord<#> 的链接错误。

## 第 3 章 ZEPHYR RTOS 应用程序开发环境和 ZEPHYR 应用程序构建原理

以下代码片段显示了通过调用 Zephyr 驱动程序 API 函数来获取设备句柄并测试其有效性的标准模式。在此示例中，涉及的设备是 uart0。

```
const struct device *dev;
dev = DEVICE_DT_GET(DT_NODELABEL(uart0));
if (!device_is_ready(dev)) {
    return;
}
```

Zephyr 为特定设备提供实用宏，例如，在可能连接 LED 的 GPIO 引脚的情况下，可以使用宏 GPIO_DT_SPEC_GET 来定义设备实例数据结构，该结构包含指向 const struct device 的指针作为其成员之一。

```
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
```

其用法在以下 blinky 示例代码片段中说明：

```
#include <zephyr.h>
#include <drivers/gpio.h>
#define SLEEP_TIME_MS 1000
#define LED0_NODE DT_ALIAS(led0)
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
void main(void) {
    int ret;
    if (!device_is_ready(led.port)) {
        return;
    }
    ret = gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
    if (ret < 0) {
        return;
    }

    while (1) {
        ret = gpio_pin_toggle_dt(&led);
        if (ret < 0) {
            return;
        }

        k_msleep(SLEEP_TIME_MS);
    }
}
```

实际驱动程序函数（例如 gpio_pin_configure() 和 gpio_pin_toggle_dt()）接收指向设备实例的指针（使用地址运算符 '&' 获得）。

blinky 应用程序使用与 main() 函数关联的（自动创建的）线程，并通过调用 k_msleep() 将此线程暂停指定的睡眠时间来实现 LED 闪烁。

使用 API 特定结构的优势在于，它使用单个变量来收集（封装）操作设备所需的所有信息。替代方案是从 devicetree 中一次提取一个细节。

给定开发板的 devicetree 可以在该开发板的目录中找到，路径为 zephyr/boards/arm/<board>，其中 nrf52840 DK 的开发板为 nrf52840dk_nrf52840。该开发板的 devicetree 文件为 nrf52840dk_nrf52840.dts，其中包含有关板载 LED 的以下部分：

```
leds {
    compatible = "gpio-leds";
    led0: led_0 {
        gpios = <&gpio0 13 GPIO_ACTIVE_LOW>;
        label = "Green LED 0";
    };
    led1: led_1 {
        gpios = <&gpio0 14 GPIO_ACTIVE_LOW>;
        label = "Green LED 1";
    };
    led2: led_2 {
        gpios = <&gpio0 15 GPIO_ACTIVE_LOW>;
        label = "Green LED 2";
    };
    led3: led_3 {
        gpios = <&gpio0 16 GPIO_ACTIVE_LOW>;
        label = "Green LED 3";
    };
};
```

使用此 devicetree，语句 static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios); 中的宏展开将变量 led 初始化为 gpio_dt_spec 类型的结构体，其中设备指针指向 GPIO 控制器 &gpio0，引脚号设置为 13，标志 led.dt_flags 设置为 GPIO_ACTIVE_LOW。

### GPIO 输入

读取输入引脚主要有两种方式：一是通过反复调用 gpio_pin_get_dt() 轮询引脚电平以跟踪引脚状态，从而能够检测状态变化；二是配置引脚以生成边沿变化中断。持续轮询引脚虽然在概念上简单且易于实现，但会导致功耗增加。使用边沿触发中断时，当引脚状态发生变化时，CPU 会自动收到通知。这种方法使 CPU 无需持续轮询引脚状态，并且还有一个潜在的额外优势：如果需要，CPU 可以在按钮按下之间进入睡眠模式，仅在按钮状态发生变化时被唤醒。边沿触发中断只能配置在配置为输出引脚的 GPIO 引脚上。

zephyr\samples\basic\button 示例演示了用于操作引脚的轮询和中断驱动方法，以及将按钮状态与相应 LED 状态镜像的方法。此示例说明了在应用程序中使用线程和中断。

在 GPIO 引脚上设置中断涉及在该引脚上配置中断，并将回调函数中断服务例程与该中断关联。

在所选引脚上配置中断使用 gpio_pin_interrupt_config_dt() 函数，将 devicetree 中给出的引脚规范和中断配置标志作为参数传递。中断配置标志配置触发条件，可以是在上升沿、下降沿或两者上触发中断——换句话说，是在逻辑电平 1、逻辑电平 0 或两者变化时触发。例如，gpio_pin_interrupt_config_dt(&button, GPIO_INT_EDGE_TO_ACTIVE); 将在 button.pin 上发生逻辑电平 1 变化时配置触发中断。

设置中断处理程序回调需要定义（编写）中断服务例程，然后将回调函数与中断本身关联。回调函数的签名（函数原型）为

```
void pin_isr(const struct device *dev, struct gpio_callback *cb, gpio_port_pins_t pins);
```
