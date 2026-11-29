
Interrupt generated when button is pressed ISR releases write binary semaphore

Write binary semaphore

button 1

```
Message generating and sending thread
while (write binary semaphore not taken) {
// do nothing
}
if (message queue not full) {
take write binary semaphore
take write binary semaphore
// iteration till it is released
}
```

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_239_0.png)

Interrupt generated when button is pressed ISR releases read binary semaphore

Read binary semaphore

button 2

```
Message generating and sending thread
while (read binary semaphore not taken) {
// do nothing
}
if (message queue not empty) {
take read binary semaphore
take read binary semaphore
// iteration till it is released
}
```

## Figure 5-2. Button presses controlling message queue reading and writing

In this scenario, a button 1 press interrupt handler issues a give operation to a synchronizing binary semaphore, the sender semaphore, that the message sending thread is blocking on.

The message sending thread, itself, runs in a loop. At the start of the loop, the thread performs a take operation on the synchronizing binary semaphore. This means that it will block on the next loop iteration unless a button 1 press has released the synchronizing sender semaphore. Once unblocked, the thread posts a message to the message queue. The message data specifies which led to flash and the number of times to flash it. When the message queue is full, a “mailbox full” message is sent to the console, and the button 1 press will have no other effect.

The button 2 press interrupt handler issues a give operation to a synchronizing binary semaphore, the receiving semaphore, that the receiving thread is blocking on. In this case, also, the message receiving thread, itself, runs in a loop. At the start of the loop, the thread performs a take operation on the synchronizing binary semaphore. This means that it will block on the next loop iteration unless a button 2 press has released the synchronizing sender semaphore. Once unblocked, the thread will get a message from the message queue. The receiving thread will send details of the received message to the console, and based on the information in the message, it will flash the designated led the specified number of times. While the LED is being flashed, a busy flag is set, and if button 2 is pressed while flashing is in progress, then a “busy” message will be sent to the console, and the button 2 press handler will not retrieve a message from the message queue. If the message queue is empty, an “empty mailbox” message is sent to the console.

The code snippets for defining the message type to be stored in the message queue and for setting up the circular buffer memory for the message queue is shown as follows:

```
struct k_msgq shd_msgq;
struct data_item_type {
    uint32_t num_flashes;
    uint32_t which_led;
};
char __aligned(4) shd_msgq_buffer[10U * sizeof(struct data_item_type)];
void main(void) {
    ...
    k_msgq_init(
        &shd_msgq, shd_msgq_buffer, sizeof(struct data_item_type), 10U);
    ...
}
```

The array of messages to use in the application is set up and initialized as follows:

```
struct data_item_type {
    uint32_t num_flashes;
    uint32_t which_led;
};
struct data_item_type test_patterns[10];
struct patternsCollection {
    uint32_t size;
    struct data_item_type * patterns;
} patternData;
void init_test_patterns(struct data_item_type* test_patterns_array, uint32_t arr_size) {
    int i;
```

```
for (i = 0; i < 10; i++) {
    test_patterns_array[i].num_flashes =
        (sys_rand32_get() % 10U) + 1;
    test_patterns_array[i].which_led =
        (sys_rand32_get() % 2U) + 1;
    }
}
```

```
void main(void) {
...
init_test_patterns(test_patterns,
    sizeof(test_patterns) / sizeof (struct data_item_type));
patternData.size =
    sizeof(test_patterns) / sizeof (struct data_item_type);
patternData.patterns = test_patterns;
...
}
```

The global variables corresponding to the two buttons and their associated callback structures are defined in the following way:

```
static const struct gpio_dt_spec button1 =
    GPIO_DT_SPEC_GET_OR(SW0_NODE, gpios, {0});
static struct gpio_callback button1_cb_data;
static const struct gpio_dt_spec button2 =
    GPIO_DT_SPEC_GET_OR(SW1_NODE, gpios, {0});
static struct gpio_callback button2_cb_data;
```

The code for the global “working” flag and for the button press interrupt callback functions is defined as shown in the next code snippet:

```
uint32_t working = 0;
```

```
void button1_pressed(const struct device *dev,
                     struct gpio_callback *cb, uint32_t pins)
{
    printk("Button1 pressed at %" PRIu32 "\n", k_cycle_get_32()));
    /* triggers posting of data to message queue */
    k_sem_give(&b1_sem);
    printk("button1 press sem give \n");
}
```

```
void button2_pressed(const struct device *dev,
                     struct gpio_callback *cb, uint32_t pins){
    printk("Button2 pressed at %" PRIu32 "\n", k_cycle_get_32()));
    if (!working){
        /* Triggers retrieval of message from message queue */
        k_sem_give(&b2_sem);}
    else {
        printk("Busy\n");
    }
}
```

The code in main for setting up the button interrupt handlers is shown next:

```
void main(void) {
    ...
    if (!device_is_ready(button1.port)) {
        printk("Error: button1 device %s is not ready\n",
               button1.port->name);
        return;
    }
    if (!device_is_ready(button2.port)) {
        printk("Error: button2 device %s is not ready\n",
               button2.port->name);
        return;
    }

    ret = gpio_pin_config_dt(&button1, GPIO_INPUT);
    if (ret != 0) {
        printk("Error %d: failed to configure %s pin %d\n",
               ret, button1.port->name, button1.pin);
        return;
    }

    ret = gpio_pin_config_dt(&button2, GPIO_INPUT);
    if (ret != 0) {
        printk("Error %d: failed to configure %s pin %d\n",
               ret, button1.port->name, button1.pin);
        return;
    }

    ret = gpio_pin_interrupt_configure_dt(&button1,
        GPIO_INT_EDGE_TO_ACTIVE);
    if (ret != 0) {
        printk("Error %d: failed to configure interrupt on %s pin %d\n",
               ret, button1.port->name, button1.pin);
        return;
    }

    ret = gpio_pin_interrupt_configure_dt(&button2,
        GPIO_INT_EDGE_TO_ACTIVE);
    if (ret != 0) {
        printk("Error %d: failed to configure interrupt on %s pin %d\n",
               ret, button2.port->name, button2.pin);
        return;
    }

    gpio_init_callback(&button1_cb_data, button1_pressed,
                       BIT(button1.pin));
    gpio_add_callback(button1.port, &button1_cb_data);
    printk("Set up button at %s pin %d\n", button1.port->name,
           button1.pin);

    gpio_init_callback(&button2_cb_data, button2_pressed,
                       BIT(button2.pin));
    gpio_add_callback(button2.port, &button2_cb_data);
    printk("Set up button at %s pin %d\n", button2.port->name,
           button2.pin);

}
...
```

## CHAPTER 5 MESSAGE QUEUES, PIPES, MAILBOXES, AND WORKQUEUES

As shown in the diagram illustrating how the code works and a description of how the application works, it can be seen that the application is relatively straightforward. Much of the detailed work lies in understanding Zephyr's GPIO framework and how it is implemented on a particular target processor and target board.

This involves understanding how to use the various convenience macros provided by Zephyr for configuring the GPIO pins as either input pins or output pins. In this example, the output pins of interest are those that drive the leds on the target board. In this example, just two LEDs, led1 and led2, are used. The code snippets for setting these up follow next:

Zephyr convenience macros can be used to define global variables led1 and led2 based on aliases set up in the devicetree configuration file.

```
static struct gpio_dt_spec led1 =
    GPIO_DT_SPEC_GET_OR(DT_ALIAS(led0),
    gpios, {0});
static struct gpio_dt_spec led2 =
    GPIO_DT_SPEC_GET_OR(DT_ALIAS(led1),
    gpios, {0});
```

The leds are configured and set up as shown in the following code:

```
void main(void) {
...
if (led1.port && !device_is_ready(led1.port)) {
    printk("Error %d: LED device %s is not ready, ignoring it\n",
           ret, led1.port->name);
    led1.port = NULL;
}

if (led1.port) {
    ret = gpio_pin_configure_dt(&led1, GPIO_OUTPUT);
    if (ret != 0) {
        printk("Error %d: failed to configure LED device %s pin %d\n",
               ret, led1.port->name, led1.pin);
        led1.port = NULL;
    } else {
        printk("Set up LED at %s pin %d\n",
               led1.port->name, led1.pin);
    }
}

if (led2.port && !device_is_ready(led2.port)) {
```
