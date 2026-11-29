```
14 | CommunityFibre10Gb_73C2E           24 | 120 | -83 |
WPA/WPA2 | 80:69:1                    A:77:3C:31
15 |                                   0 | 6 | -84 |
WPA/WPA2 | 86:69:1                    A:77:3C:2F
16 | VM3343038                         9 | 1 | -85 |
WPA/WPA2 | AC:F8:C                    C:50:07:6E
17 | Virgin Media                      12 | 1 | -85 |
Open | BE:F8:C                        C:50:07:6E
Scan request done
```

The prj.conf file shows the configuration details to use for this kind of application.

```
CONFIG_WIFI=y
CONFIG_WIFI_NRF700X=y
CONFIG_NET_L2_WIFI_MGMT=y
CONFIG_HEAP_MEM_POOL_SIZE=25000
# System settings
CONFIG_NEWLIB_LIBC=y
# Networking
CONFIG_NETWORKING=y
CONFIG_NET_L2_ETHERNET=y
CONFIG_NET_NATIVE=n
CONFIG_NET_OFFLOAD=y
CONFIG_INIT_STACKS=y
# Memories
CONFIG_MAIN_STACK_SIZE=4096
# Debugging
CONFIG_STACK_SENTINEL=y
CONFIG_DEBUG_COREDUMP=y
CONFIG_DEBUG_COREDUMP_BACKEND_LOGGING=y
CONFIG_DEBUG_COREDUMP_MEMORY_DUMP_MIN=y
```