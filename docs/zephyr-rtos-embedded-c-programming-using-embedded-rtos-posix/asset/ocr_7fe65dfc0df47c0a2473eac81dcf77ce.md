```
struct net_if *wifi_iface = net_if_lookup_by_dev(dev);
/* As both are Ethernet, need to set a specific
interface*/
net_if_set_default(wifi_iface);
net_config_init_app(dev, "Initializing network");
#endif
```

The prj.conf file contains a great deal of network configuration, memory, protocol stack, and shell configuration entries and is shown here:

```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y

# wpa supplicant
CONFIG_WPA_SUPP=y
CONFIG_NET_L2_WIFI_SHELL=y

# System settings
CONFIG_NEWLIB_LIBC=y
CONFIG_NEWLIB_LIBC_NANO=n

# Networking
CONFIG_NETWORKING=y
CONFIG_NET_SOCKETS=y
CONFIG_NET_LOG=y
CONFIG_NET_IPV6=y
CONFIG_NET_IPV4=y
CONFIG_NET_UDP=y
CONFIG_NET_TCP=y
CONFIG_NET_DHCPv4=y
CONFIG_DNS_RESOLVER=y

CONFIG_NET_STATISTICS=y
CONFIG_NET_STATISTICS_WIFI=y
CONFIG_NET_STATISTICS_USER_API=y
```