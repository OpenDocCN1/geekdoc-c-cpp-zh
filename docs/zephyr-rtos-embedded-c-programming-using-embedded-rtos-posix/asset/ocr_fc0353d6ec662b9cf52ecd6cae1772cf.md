The threads all have the same priority, and main.c does not contain a main() function.

The led blinking functions blink0 and blink1 make use of a led blinking helper function blink() defined as follows:

```
void blink(const struct led *led, uint32_t sleep_ms,
uint32_t id) {
    const struct device *gpio_dev;
    int cnt = 0;
    int ret;
    gpio_dev = device_get_binding(led->gpio_dev_name);
    if (gpio_dev == NULL) {
        printk("Error: didn't find %s device\n",
            led->gpio_dev_name);
        return;
    }
    ret = gpio_pin_configure(gpio_dev, led->gpio_pin, led-
        >gpio_flags);
    if (ret != 0) {
        printk("Error %d: failed to configure pin %d
        '%s'\\n",
            ret, led->gpio_pin, led->gpio_pin_name);
        return;
    }
    while (1) {
        gpio_pin_set(gpio_dev, led->gpio_pin, cnt % 2);
        struct printk_data_t tx_data = { .led = id, .cnt
        = cnt };
        size_t size = sizeof(struct printk_data_t);
        char *mem_ptr = k_malloc(size);
        __ASSERT_NO_MSG(mem_ptr != 0);
        memcpy(mem_ptr, &tx_data, size);
    }
```