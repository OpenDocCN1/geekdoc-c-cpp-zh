```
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
printk("Invalid led\\n");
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
```