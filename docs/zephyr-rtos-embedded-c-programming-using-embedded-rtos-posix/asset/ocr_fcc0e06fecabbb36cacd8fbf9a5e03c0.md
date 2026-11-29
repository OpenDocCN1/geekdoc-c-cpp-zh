BT_LE_CONN_PARAM_DEFAULT, in zephyr/bluetooth/conn.h, defines the default connection parameters, which are 30-50 ms for the connection interval and 4 s for the timeout value. It is defined as

```
BT_LE_CONN_PARAM(BT_GAP_INIT_CONN_INT_MIN, \
 BT_GAP_ INIT_CONN_ INT_MAX, \
 0, 400)
```

BT_CONN_LE_CREATE_CONN defines default LE create connection parameters that specify continuous scanning, by setting the scan interval equal to the scan window. It is defined as

```
BT_CONN_LE_CREATE_PARAM(BT_CONN_LE_OPT_NONE, \
 BT_GAP_SCAN_FAST_INTERVAL, \
 BT_GAP_SCAN_FAST_INTERVAL)
```

The connection callbacks for connection events are set up using the macro BT_CONN_CB_DEFINE as follows:

```
BT_CONN_CB_DEFINE(conn_callbacks) = {
 .connected = connected,
 .disconnected = disconnected,
};
```

which invokes other macros to carry out the low-level work involved.

The connected function's main task is to fill out a bt_gatt_discover_params instance, static struct bt_gatt_discover_params discover_params, and then to call bt_gatt_discover. struct bt_gatt_discover_params contains a pointer to the discovery function and is initialized like this discover_params.func = discover_func; The job of the discovery function is to carry out the discovery process by invoking bt_gatt_discover and then to subscribe to the required service by calling bt_gatt_