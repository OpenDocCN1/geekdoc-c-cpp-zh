```
typedef int (*sample_driver_write_t)(const struct device *dev,
void *buf);
typedef int (*sample_driver_set_callback_t)(const struct
device *dev,
sample_driver_callback_t cb, void *context);
typedef int (*sample_driver_state_set_t)(const struct device
*dev, bool active);
__subsystem struct sample_driver_api {
    sample_driver_write_t write;
    sample_driver_set_callback_t set_callback;
    sample_driver_state_set_t state_set;
};
```

> /* Write some processed data to the sample driver
>  * After processing the data received in the sample driver
> callback,
>  * write this processed data back to the driver.
>  * dev - Sample driver device
>  * buf - Processed data, of size SAMPLE_DRIVER_MSG_SIZE
>  * return 0 Success, nonzero if an error occurred
>  */

```
__syscall int sample_driver_write(const struct device *dev,
void *buf);
static inline int z_impl_sample_driver_write(const struct
device *dev, void *buf) {
    const struct sample_driver_api *api = dev->api;
    return api->write(dev, buf);
}
```

```
__subsystem struct sample_driver_api {
    sample_driver_write_t write;
```