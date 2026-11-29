```
net_mgmt(NET_REQUEST_ETHERNET_SET_MAC_
ADDRESS, iface,
           &params, sizeofof(params));
ret = net_if_up(iface);
if (ret) {
    LOG_ERR("Cannot bring up iface (%d)", ret);
    return ret;
}

LOG_INF("OTP not programmed, proceeding with local
MAC: %s",
        net_sprint_ll_addr(
            net_if_get_link_addr(iface)->addr,
            net_if_get_link_addr(iface)->len));
}

while (1) {
    wifi_scan();
    k_sleep(K_SECONDS(CONFIG_WIFI_SCAN_INTERVAL_S));
}

return 0;
}
```

The output when the basic scanning options are chosen should be
something like the following:

```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
[00:00:00.403,625] <inf> wifi_nrf: Firmware (v1.2.8.1) booted
successfully
```