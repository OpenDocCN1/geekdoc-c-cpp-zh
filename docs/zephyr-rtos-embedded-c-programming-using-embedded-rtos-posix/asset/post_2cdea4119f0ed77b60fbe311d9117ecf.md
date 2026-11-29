
```c
struct net_buf_simple *ad)
{
    char dev[BT_ADDR_LE_STR_LEN];
    bt_addr_le_to_str(addr, dev, sizeof(dev));
    printk("[DEVICE]: %s, AD evt type %u, AD data len %u, RSSI %i\n",
           dev, type, ad->len, rssi);
    if (type == BT_GAP_ADV_TYPE_ADV_IND ||
        type == BT_GAP_ADV_TYPE_ADV_DIRECT_IND) {
        bt_data_parse(ad, eir_found, (void *) addr);
    }
}
```

BT_GAP_ADV_TYPE_ADV_IND - identifies scannable and connectable advertising.

BT_GAP_ADV_TYPE_ADV_DIRECT_IND - identifies directed connectable advertising.

The logical expression

```c
(type == BT_GAP_ADV_TYPE_ADV_IND ||
 type == BT_GAP_ADV_TYPE_ADV_DIRECT_IND)
```

therefore selects connectable advertising events. In the example, the objective is to find a peripheral providing an HR (heart rate) service that can be “connected to.”

When such an event is identified, the data associated with it is parsed by calling the API function bt_data_parse(ad, eir_found, (void *) addr). This is a helper function used when parsing basic data types that occur in Extended Inquiry Response (EIR), Advertising Data (AD), and OOB data blocks. Its common use occurs when it is called inside the callback function passed to bt_le_scan_start(). Its function prototype, declared in the header file "bluetooth.h", is

## CHAPTER 7 DEVELOPING ZEPHYR BLE APPLICATIONS

```c
void bt_data_parse ( struct net_buf_simple * ad,
                     bool(*) ( struct bt_data *data, void *user_data) func,
                     void * user_data
                   )
```

where the parameters are as follows:

- ad – Advertising data as passed to the bt_le_scan_cb_t callback
- func – A callback function that will be called for each element in the advertising data, which returns a boolean, true or false, value, which, if true, causes parsing to continue and, if false, stops parsing
- user_data – A pointer to user data to be passed to the callback function

void bt_data_parse is destructive, in the sense that it consumes ad when parsing. It is the responsibility of the application to create a copy of the original data if that data is to be used later on.

The code for eir_found is shown in the next code snippet. It looks for an advertisement from a peripheral with the sought for UUID, and if it finds one, it attempts to create a connection to it.

```c
static bool eir_found (struct bt_data *data, void *user_data)
{
    bt_addr_le_t *addr = user_data;
    int i;
    printk("[AD]: %u data_len %u\n", data->type,
           data->data_len);
    switch (data->type) {
    case BT_DATA_UUID16_SOME:
    case BT_DATA_UUID16_ALL:
        if (data->data_len % sizeof(uint16_t) != 0U) {
            printk("AD malformed\n");
            return true;
        }
        for (i = 0; i < data->data_len; i += sizeof(uint16_t)) {
            struct bt_le_conn_param *param;
            struct bt_uuid *uuid;
            uint16_t u16;
            int err;
            memcpy(&u16, &data->data[i], sizeof(u16));
            uuid = BT_UUID_DECLARE_16(sys_le16_to_cpu(u16));
            if (bt_uuid_cmp(uuid, BT_UUID_HRS)) {
                continue;
            }
            err = bt_le_scan_stop();
            if (err) {
                printk("Stop LE scan failed (err %d)\n", err);
                continue;
            }
            param = BT_LE_CONN_PARAM_DEFAULT;
            err = bt_conn_le_create(addr, BT_CONN_LE_CREATE_CONN, param, &default_conn);
            if (err) {
                printk("Create conn failed (err %d)\n", err);
                start_scan();
            }
        }
        return false;
    }
    return true;
}
```

Recall that advertising data is made up of Advertising Data (AD) elements, where each element has the following structure:

- 1st byte - Length of the element (excluding the length of byte itself)
- 2nd byte - AD type - Specifies the type of data is included in the element
- AD data – The actual data

The possible AD type values are listed on the Bluetooth SIG website [5]. Here, the type values of interest are the following two.

BT_DATA_UUID16_SOME has a #define of 0x02, which implies that the data has 16-bit Service Class UUIDs available, but that this is not a complete list and more are available.

BT_DATA_UUID16_ALL has a #define of 0x03, which implies that the data is a complete list of 16-bit Service Class UUIDs.

data->data_len % sizeof(uint16_t) != 0u checks that the data is well formed, which requires it to be a multiple of 2 bytes.

BT_UUID_DECLARE_16(sys_le16_to_cpu(u16)) returns a pointer to a generic UUID given a 16-bit UUID value in host endian format. sys_le16_to_cpu takes a 16-bit integer in little-endian format and converts it from little-endian to host endianness.

UUIDs are compared with bt_uuid_cmp(), which has the function prototype (defined in the header file uuid.h).

```c
int bt_uuid_cmp ( const struct bt_uuid * u1, const struct bt_uuid * u2 )
```

It returns a negative value if u1 < u2, 0 if u1 == u2, and a positive value otherwise.

If uuid matches the uuid for the heart rate service, then the value returned is 0. This is interpreted as false, and the next statement executed if there is a match is err = bt_le_scan_stop();. If bt_le_scan_stop() stops scanning without error, then bt_conn_le_create is called.

The bt_conn_le_create function prototype is defined in the header file zephyr/bluetooth/conn.h. bt_conn_le_create attempts to create an LE connection to a remote device given its address. It uses the BLE General Connection Establishment procedure. It should be noted that an application must disable explicit scanning before attempting to initiate a new BLE connection. The return value is 0 on success or a nonzero error code otherwise. The function prototype and descriptions of the various parameters follow.

```c
int bt_conn_le_create ( const bt_addr_le_t * peer,
                          const struct bt_conn_le_create_param * create_param,
                          const struct bt_le_conn_param * conn_param,
                          struct bt_conn ** conn
                        )
```

The parameters are as follows:

- peer – The remote address
- create_param – The connection parameters for the connection to be created
- conn_param – The initial parameters to be used in trying to create the BLE connection
- conn – A pointer to a valid connection object on success

BT_LE_CONN_PARAM_DEFAULT, in zephyr/bluetooth/conn.h, defines the default connection parameters, which are 30-50 ms for the connection interval and 4 s for the timeout value. It is defined as

```c
BT_LE_CONN_PARAM(BT_GAP_INIT_CONN_INT_MIN, \
 BT_GAP_INIT_CONN_INT_MAX, \
 0, 400)
```

BT_CONN_LE_CREATE_CONN defines default LE create connection parameters that specify continuous scanning, by setting the scan interval equal to the scan window. It is defined as

```c
BT_CONN_LE_CREATE_PARAM(BT_CONN_LE_OPT_NONE, \
 BT_GAP_SCAN_FAST_INTERVAL, \
 BT_GAP_SCAN_FAST_INTERVAL)
```

The connection callbacks for connection events are set up using the macro BT_CONN_CB_DEFINE as follows:

```c
BT_CONN_CB_DEFINE(conn_callbacks) = {
 .connected = connected,
 .disconnected = disconnected,
};
```

which invokes other macros to carry out the low-level work involved.

The connected function's main task is to fill out a bt_gatt_discover_params instance, static struct bt_gatt_discover_params discover_params, and then to call bt_gatt_discover. struct bt_gatt_discover_params contains a pointer to the discovery function and is initialized like this discover_params.func = discover_func; The job of the discovery function is to carry out the discovery process by invoking bt_gatt_discover and then to subscribe to the required service by calling bt_gatt_subscribe. One of the arguments passed to bt_gatt_discover is a struct bt_gatt_subscribe_params instance subscribe_params, which contains a function pointer to a notify function that will handle notifications. discover_params and subscribe_params are defined as static global variables.

```c
static struct bt_gatt_discover_params discover_params;
static struct bt_gatt_subscribe_params subscribe_params;
```

A static global variable uuid is also defined and initialized to 0.

```c
static struct bt_uuid_16 uuid = BT_UUID_INIT_16(0);
```

The whole process of connecting and subscribing is fairly logical, but, as always, the “devil lies in the detail.”

### Overview of the Connected Function

The code for the connected function is listed in the following code snippet:

```c
static void connected(struct bt_conn *conn, uint8_t conn_err)
{
    char addr[BT_ADDR_LE_STR_LEN];
    int err;

    bt_addr_le_to_str(bt_conn_get_dst(conn), addr,
                      sizeof(addr));

    if (conn_err) {
        printk("Failed to connect to %s (%u)\n", addr,
               conn_err);

        bt_conn_unref(default_conn);
        default_conn = NULL;
        start_scan();
        return;
    }
}
```
