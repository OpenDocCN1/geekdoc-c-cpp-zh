```
err = bt_enable(NULL);
if (err) {
  printk("Bluetooth init failed (err %d)\n", err);
  return;
}

bt_ready());
bt_conn_auth_cb_register(&auth_cb_display);
while (1) {
  k_sleep(K_SECONDS(1));
  /* Heartrate measurements simulation */
  hrs_notify();
  /* Battery level simulation */
  bas_notify();
}
}
```

Here, a mobile phone is acting as a central. The Zephyr source tree contains many examples of implementing centrals on BLE-enabled boards such as the nRF52840 DK. They include a central_hr example, which will be reviewed next.

# Bluetooth: Central/Heart Rate Monitor

This example, samples/bluetooth/central_hr, specifically looks for heart rate monitors and reports the heart rate readings once connected.

The code shows a typical approach to searching for particular peripherals and, then, connecting to a desired peripheral when it is found.

The main() function is very simple:

```
void main(void)
{
  int err;
```