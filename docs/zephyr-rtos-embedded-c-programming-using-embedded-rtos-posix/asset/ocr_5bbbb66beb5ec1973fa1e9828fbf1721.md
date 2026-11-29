# CHAPTER 7 DEVELOPING ZEPHYR BLE APPLICATIONS

```
void bt_data_parse ( struct net_buf_simple * ad,
                     bool(*) ( struct bt_data *data, void *user_
                     data) func,
                     void * user_data
                   )
```

where the parameters are as follows:

+   - ad – Advertising data as passed to the bt_le_scan_cb_t callback
+   - func – A callback function that will be called for each element in the advertising data, which returns a boolean, true or false, value, which, if true, causes parsing to continue and, if false, stops parsing
+   - user_data – A pointer to user data to be passed to the callback function#

void bt_data_parse is destructive, in the sense that it consumes ad when parsing. It is the responsibility of the application to create a copy of the original data if that data is to be used later on.

The code for eir_found is shown in the next code snippet. It looks for an advertisement from a peripheral with the sought for UUID, and if it finds one, it attempts to create a connection to it.

```
static bool eir_found (struct bt_data *data, void *user_data)
{
    bt_addr_le_t *addr = user_data;
    int i;
    printk("[AD]: %u data_len %u\n", data->type,
           data->data_len);
    switch (data->type) {
    case BT_DATA_UUID16_SOME:
    case BT_DATA_UUID16_ALL:
```