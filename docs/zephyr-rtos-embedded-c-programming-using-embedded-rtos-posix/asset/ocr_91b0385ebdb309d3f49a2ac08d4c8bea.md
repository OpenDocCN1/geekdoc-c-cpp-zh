```
Button1 pressed at 284551
Work submitted
Button1 pressed at 536600
Work submitted
```

# Simple Workqueue Example 3

This example involves buttons 1 and 2. When button 1 is pressed, the interrupt callback submits a work item to the workqueue and passes the led to flash and the number of flashes to the work item function. It does this by using a data structure that contains a data structure that contains a data structure containing the led number and the number of flashes information and a k_work work item and then accessing this information in the work item function using the CONTAINER_OF macro described previously.

The buttons and leds are set up as shown previously. The work items are defined as shown in the next code snippet:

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