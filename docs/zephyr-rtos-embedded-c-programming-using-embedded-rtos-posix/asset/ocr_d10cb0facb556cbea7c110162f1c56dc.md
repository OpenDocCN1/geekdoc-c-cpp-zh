# CHAPTER 7 DEVELOPING ZEPHYR BLE APPLICATIONS

The battery service (BAS) and heart rate service (HRS) notify functions that send simulated values are straightforward, as can be seen from the following code:

```
static void bas_notify(void)
{
    uint8_t battery_level = bt_bas_get_battery_level();
    battery_level--;
    if (!battery_level) {
        battery_level = 100U;
    }
    bt_bas_set_battery_level(battery_level);
}
static void hrs_notify(void)
{
    static uint8_t heartrate = 90U;
    /* Heartrate measurements simulation */
    heartrate++;
    if (heartrate == 160U) {
        heartrate = 90U;
    }
    bt_hrs_notify(heartrate);
}
```

The bt_ready() function in the application code is called after Bluetooth initialization and calls the bt_le_adv_start() function to start advertising, or sends a printk error message if advertising startup fails.

```
static void bt_ready(void)
{
    int err;
    printk("Bluetooth initialized\n");
    err = bt_le_adv_start(BT_LE_ADV_CONN_NAME, ad,
```