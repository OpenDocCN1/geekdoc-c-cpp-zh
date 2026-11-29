
struct work_context *ctx =
CONTAINER_OF(dwork, struct work_context,
timed_work);

...
}

## 简单工作队列示例 1

本示例使用前面描述的按钮按下中断处理程序代码。仅涉及一个按钮。

当按钮被按下时，中断处理程序会将一个工作项添加到系统工作队列中，该工作项将闪烁与该按钮关联的 LED（led1）五次。

```
#define SW0_NODE DT_ALIAS(sw0)

#if !DT_NODE_HAS_STATUS(SW0_NODE, okay)
#error "Unsupported board: sw0 devicetree alias is not defined"
#endif

#define SLEEP_TIME_MS 200
static const struct gpio_dt_spec button1 = GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios, {0});
static struct gpio_callback button1_cb_data;
extern void led_flash_work_handler(struct k_work *work);
K_WORK_DEFINE(button_press_work, led_flash_work_handler);
static struct gpio_dt_spec led1 = GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});
```

前面的代码片段检查目标开发板是否支持按钮 1（sw0），并定义按钮 1 变量和按钮 1 回调数据 button1_cb_data 变量。

按钮 1 按下事件回调处理程序定义如下代码片段所示：

```
void button1_pressed(const struct device *dev,
struct gpio_callback *cb, uint32_t pins){
    printk("Button1 pressed at %" PRIu32 "\n",
           k_cycle_get_32());
    k_work_submit(&button_press_work);
    printk("Work submitted\n");
}
```

发布到系统工作队列的 k_work 工作项中的按钮按下工作处理程序函数定义如下代码片段所示：

```
void led_flash_work_handler(struct k_work *work) {
    uint32_t num_flashes = 5;
    int ret;
    int i;
    for (i = 0; i < num_flashes; i++) {
        ret = gpio_pin_toggle_dt(&led1);
        if (ret < 0) {return;}
        k_msleep(SLEEP_TIME_MS);
    }
    ret = gpio_pin_toggle_dt(&led1);
    if (ret < 0) {return;}
    k_msleep(SLEEP_TIME_MS);
}
```

main() 函数设置 led1 和按钮 1 以及按钮按下中断回调函数，采用与前面示例中所示相同的方法。

构建并运行此代码将向控制台发送类似以下的输出：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1 ***
Set up button at gpio@50000000 pin 11
Set up LED at gpio@50000000 pin 13
Button1 pressed at 133805
Work submitted
Button1 pressed at 215116
Work submitted
Button1 pressed at 292387
Work submitted
and led1 will flash five times when button 1 is pressed.
```

## 简单工作队列示例 2

本示例与前面的示例类似，但在此情况下，将延迟的工作项提交到系统工作队列。延迟时间设置为五秒。结果是，按下按钮 1 后，LED 闪烁序列将在五秒延迟后显示。

本示例的代码与示例 1 的代码非常相似，区别在于使用了延迟工作提交 API。

以下代码片段显示了设置按钮按下中断处理程序以提交延迟工作队列工作项的详细信息：

```
#define SLEEP_TIME_MS 200
#define DELAY_TIME_MS 5000

static const struct gpio_dt_spec button1 = GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios, {0});
static struct gpio_callback button1_cb_data;
extern void led_flash_work_handler(struct k_work *work);
```

```
K_WORK_DELAYABLE_DEFINE(delayed_button_press_work,
	led_flash_work_handler);
static struct gpio_dt_spec led1 = GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0), gpios, {0});
void button1_pressed(const struct device *dev,
	struct gpio_callback *cb, uint32_t pins){
	printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32());
	k_work_schedule(&delayed_button_press_work,
		K_MSEC(DELAY_TIME_MS));
	printk("Work submitted\n");
}
```

K_WORK_DELAYABLE_DEFINE 宏用于创建可延迟的工作项，在调用时将调用 led_flash_work_handler。

```
K_WORK_DELAYABLE_DEFINE(delayed_button_press_work,
	led_flash_work_handler);
```

延迟工作使用 API 函数 k_work_schedule 提交，并将工作项指针和所需的时间延迟作为参数提供。

```
k_work_schedule(&delayed_button_press_work,
	K_MSEC(DELAY_TIME_MS));
```

构建并运行应用程序后，LED 闪烁序列将在按下按钮五秒后开始。发送到控制台的输出将类似于以下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1-1 ***
Set up button at gpio@50000000 pin 11
Set up LED at gpio@50000000 pin 13
Button1 pressed at 284551
Work submitted
Button1 pressed at 536600
Work submitted
```

## 简单工作队列示例 3

本示例涉及按钮 1 和按钮 2。当按下按钮 1 时，中断回调会将工作项提交到工作队列，并将要闪烁的 LED 和闪烁次数传递给工作项函数。它通过使用一个包含 LED 编号和闪烁次数信息以及 k_work 工作项的数据结构来实现，然后在工作项函数中使用先前描述的 CONTAINER_OF 宏访问此信息。

按钮和 LED 的设置与前面所示相同。工作项定义如下代码片段所示：

```
extern void led_flash_work_handler(struct k_work *work);
typedef struct work_details {
    uint32_t led_num;
    uint32_t num_flashes;
} work_data;

typedef struct parameterised_work {
    struct k_work work_to_do;
    work_data work_info;
} parameterised_work_instance;

parameterised_work_instance parameterised_work_instance1;
parameterised_work_instance parameterised_work_instance2;

K_WORK_DEFINE(button_press_work1, led_flash_work_handler);
K_WORK_DEFINE(button_press_work2, led_flash_work_handler);
```

按钮 1 和按钮 2 的按钮按下中断处理程序如下所示：

```
void button1_pressed(const struct device *dev,
 struct gpio_callback *cb, uint32_t pins){
 printk("Button1 pressed at %" PRIu32 "\n",
 k_cycle_get_32());
 k_work_submit(&parameterised_work_instance1.work_to_do);
 printk("Work submitted\n");
}
```

```
void button2_pressed(const struct device *dev,
 struct gpio_callback *cb, uint32_t pins){
 printk("Button2 pressed at %" PRIu32 "\n",
 k_cycle_get_32());
 k_work_submit(&parameterised_work_instance2.work_to_do);
 printk("Work submitted\n");
}
```

每个处理程序通过指向其嵌入其中的参数化工作实例结构体的指针来接收工作项（即，指向数据结构实例内部字段的指针，例如，针对按钮 1 的 k_work_submit(&parameterised_work_instance1.work_to_do);）。

在工作处理程序代码中，使用 CONTAINER_OF 宏获取工作处理程序函数要使用的参数。然后可以获取 LED 编号和闪烁次数。工作处理程序的代码如下：

```
void led_flash_work_handler(struct k_work *work_item) {
 uint32_t num_flashes;
 uint32_t led_num;
 int ret;
 int i;

parameterised_work_instance * pwi_p;
pwi_p = CONTAINER_OF(work_item, struct
parameterised_work,\
work_to_do);
num_flashes = (pwi_p->work_info).num_flashes;
led_num = (pwi_p->work_info).led_num;
struct gpio_dt_spec * pled;
switch (led_num) {
case 1:
pled = &led1;
break;
case 2:
pled = &led2;
break;
default:
pled = NULL;
printk("Invalid led\n");
break;
}

if (pled != NULL) {
for (i = 0; i < num_flashes; i++) {
ret = gpio_pin_toggle_dt(pled);
if (ret < 0) {
return;
}
k_msleep(SLEEP_TIME_MS);
ret = gpio_pin_toggle_dt(pled);
if (ret < 0) {
return;
}
}
k_msleep(SLEEP_TIME_MS);
}
}
}
```

parameterised_work_instance1 和 parameterised_work_instance2 在 main 中按如下方式初始化：

```
parameterised_work_instance1.work_to_do = button_press_work1;
parameterised_work_instance1.work_info.led_num = 1;
parameterised_work_instance1.work_info.num_flashes = 4;
parameterised_work_instance2.work_to_do = button_press_work2;
parameterised_work_instance2.work_info.led_num = 2;
parameterised_work_instance2.work_info.num_flashes = 7;
```

构建并运行应用程序后，按下按钮 1 将导致 led1 闪烁四次，按下按钮 2 将导致 led2 闪烁七次。

发送到控制台的输出应类似于以下内容：

```
*** Booting Zephyr OS build v3.1.99-ncs1 ***
Set up button at gpio@50000000 pin 11
Set up button at gpio@50000000 pin 12
Set up LED at gpio@50000000 pin 13
Set up LED at gpio@50000000 pin 14
Button1 pressed at 207499
Work submitted
Button2 pressed at 431291
Work submitted
```
