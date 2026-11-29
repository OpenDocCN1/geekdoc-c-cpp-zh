```
/* This fake driver demonstrates how an application can make
system calls to
* interact with a device. The driver sets up a timer which is
used to fake interrupts. */
#define DEV_DATA(dev) ((struct sample_driver_foo_dev_data
*(const)(dev)->data)

struct sample_driver_foo_dev_data {
    const struct device *dev;
    sample_driver_callback_t cb;
    void *cb_context;
    struct k_timer timer; /* to fake 'interrupts' */
    uint32_t count;
};

static int sample_driver_foo_write(const struct device *dev,
void *buf) {
    LOG_DBG("%s(%p, %p)", __func__, dev, buf);
    return 0;
}

static int sample_driver_foo_set_callback(const struct
device *dev,
sample_driver_callback_t cb, void *context) {
    struct sample_driver_foo_dev_data *data = DEV_DATA(dev);
    int key = irq_lock();
    data->cb_context = context;
    data->cb = cb;
    irq_unlock(key);
    return 0;
}
```