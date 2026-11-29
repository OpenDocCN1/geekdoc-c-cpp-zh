The command for reporting Wi-Fi status is fairly straightforward and depends on knowing the various WI-FI API methods to use and how to generate suitably formatted text strings to use with LOG_INF.

```
static int cmd_wifi_status(void)
{
    struct net_if *iface = net_if_get_default();
    struct wifi_iface_status status = { 0 };
    if (net_mgmt(NET_REQUEST_WIFI_IFACE_STATUS, iface,
                &status, sizeof(struct wifi_iface_status))) {
        LOG_INF("Status request failed");
        return -ENOEXEC;
    }

    LOG_INF("======================");
    LOG_INF("State: %s", wifi_state_txt(status.state));
    if (status.state >= WIFI_STATE_ASSOCIATED) {
        uint8_t mac_string_buf[sizeof("xx:xx:xx:xx
        :xx:xx")];
        LOG_INF("Interface Mode: %s",
                wifi_mode_txt(status.iface_mode));
        LOG_INF("Link Mode: %s",
                wifi_link_mode_txt(status.link_mode));
        LOG_INF("SSID: %-32s", status.ssid);
        LOG_INF("BSSID: %s",
                net_sprint_ll_addr_buf(
                    status.bssid, WIFI_MAC_ADDR_LEN,
                    mac_string_buf, sizeof(mac_
                    string_buf)));
        LOG_INF("Band: %s", wifi_band_txt(status.band));
        LOG_INF("Channel: %d", status.channel);
        LOG_INF("Security: %s", wifi_security_txt(status.
                security));
    }
}
```