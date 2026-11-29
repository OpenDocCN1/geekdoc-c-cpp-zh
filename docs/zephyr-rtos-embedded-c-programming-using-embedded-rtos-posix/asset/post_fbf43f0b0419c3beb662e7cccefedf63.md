
```c
#if defined(CLOCK_FEATURE_HFCLK_DIVIDE_PRESENT) || defined(NRF_CLOCK_HAS_HFCLK192M)
nrf_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK,
    NRF_CLOCK_HFCLK_DIV_1);
#endif

k_sleep(K_SECONDS(1));
printk("Starting %s with CPU frequency: %d MHz\n",
    CONFIG_BOARD, SystemCoreClock / MHz(1));
if (!is_mac_addr_set(net_if_get_default())) {
    struct net_if *iface = net_if_get_default();
    int ret;
    struct ethernet_req_params params;
    /* Set a local MAC address with a Nordic OUI */
    if (net_if_is_up(iface)) {
        ret = net_if_down(iface);
        if (ret) {
            LOG_ERR("Cannot bring down iface (%d)", ret);
            return ret;
        }
    }

    ret = net_bytes_from_str(params.mac_address.addr,
        sizeof(CONFIG_WIFI_MAC_ADDRESS),
        CONFIG_WIFI_MAC_ADDRESS);
    if (ret) {
        LOG_ERR("Failed to parse MAC address: %s (%d)", CONFIG_WIFI_MAC_ADDRESS, ret);
        return ret;
    }
}
```

```c
net_mgmt(NET_REQUEST_ETHERNET_SET_MAC_ADDRESS, iface,
         &params, sizeof(params));
ret = net_if_up(iface);
if (ret) {
    LOG_ERR("Cannot bring up iface (%d)", ret);
    return ret;
}

LOG_INF("OTP not programmed, proceeding with local MAC: %s",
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

The output when the basic scanning options are chosen should be something like the following:

```
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
[00:00:00.403,625] <inf> wifi_nrf: Firmware (v1.2.8.1) booted successfully
```

Starting nrf7002dk_nrf5340_cpuapp with CPU frequency: 128 MHz

Scan requested

| Num | SSID (len) | Chan | RSSI | Security | BSSID |
|-----|------------|------|------|----------|-------|
| 1 | BTWi-fi 7 | 6 | -64 | Open | EA:AD:A6:E0:83:23 |
|   |            |      |      | WPA/WPA2 | E8:AD:A6:E0:81:22 |
| 2 | BTBhub6-35MR 12 | 6 | -66 | WPA/WPA2 | E8:AD:A6:E0:81:22 |
| 3 | BTWi-fi 8 | 36 | -67 | Open | EA:AD:A6:E0:82:21 |
|   |            |      |      | WPA/WPA2 | E8:AD:A6:E0:81:22 |
| 4 | SKYJ6AQ5 8 | 11 | -72 | WPA/WPA2 | 9C:31:C3:7E:A0:A1A |
| 5 | HPE71on.83B7E9 14 | 6 | -72 | Open | 02:27:57:0F:E3:0D |
| 6 | CommunityFibre10Gb_4B8AD 24 | 6 | -73 | WPA/WPA2 | E8:9F:80:94:BB:8AE |
| 7 | DIRECT-95-HP ENVY 7640 series 29 | 6 | -73 | WPA/WPA2 | D0:BF:9C:69:AC:96 |
| 8 | 0 | 6 | -74 | WPA/WPA2 | EE:9F:80:94:BB:8AE |
| 9 | SKYPVCF8 8 | 11 | -75 | WPA/WPA2 | 50:70:43:D0:96:AA |
| 10 | VM2185960 9 | 1 | -77 | WPA/WPA2 | 94:98:8F:F0:33:4D |
| 11 | Granie's house 16 | 9 | -80 | Open | 10:27:F5:25:96:66 |
| 12 | TP-Link_Guest_5DCO 18 | 2 | -81 | Open | BA:AF:97:88:5D:B2 |
| 13 | FFFFFF 6 | 11 | -82 | WPA/WPA2 | 90:70:65:0E:8C:19 |
| 14 | CommunityFibre10Gb_73C2E 24 | 120 | -83 | WPA/WPA2 | 80:69:1A:77:3C:31 |
| 15 | 0 | 6 | -84 | WPA/WPA2 | 86:69:1A:77:3C:2F |
| 16 | VM3343038 9 | 1 | -85 | WPA/WPA2 | AC:F8:CC:50:07:6E |
| 17 | Virgin Media 12 | 1 | -85 | Open | BE:F8:CC:50:07:6E |

Scan request done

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

## CHAPTER 12 ZEPHYR RTOS WIFI APPLICATIONS

```
# Logging
CONFIG_LOG=y
CONFIG_PRINTK=y
# If below config is enabled, printk logs are
# buffered. For unbuffered messages, disable this.
CONFIG_LOG_PRINTK=n

# A higher timeout should be used for a crowded environment.
CONFIG_NET_MGMT_EVENT_QUEUE_TIMEOUT=5000

# Raw scan Options
CONFIG_WIFI_MGMT_RAW_SCAN_RESULTS=n
CONFIG_WIFI_MGMT_RAW_SCAN_RESULTS_ONLY=n

CONFIG_WIFI_MGMT_SCAN_DWELL_TIME_ACTIVE=50
CONFIG_WIFI_MGMT_SCAN_DWELL_TIME_PASSIVE=130
```

The CMakeLists.txt file is quite straightforward:

```
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(nrf_wifi_scan)
target_include_directories(app PUBLIC ${ZEPHYR_BASE}/
subsys/net/ip)
target_sources(app PRIVATE
    src/main.c
)
```

It provides the path to the include file “net_private.h” discussed in the aforementioned walkthrough.

## Exploring the nRF Connect SDK Wi-Fi Shell Example

This example implements a UART CLI shell that has Wi-Fi commands that can be used to test out the nRF7002 chip. It provides not only basic TCP/IP commands but also Wi-Fi subcommands such as scan, connect, disconnect, status, and statistics, and subcommands for configuring power saving modes and options and an add subcommand for adding a network to the credential storage with <SSID>, <Passphrase>, and other parameters. The example documentation at nRF/samples/wifi/shell/README.rst should be consulted for the full details.

Once the application has been built and a connection with a terminal such as, for example, PuTTY on Windows or minterm on Linux has been established, various shell commands can be run to, for example, connect to an access point router, check the DHCP IP address and DNS configuration of the nRF7002 DK Wi-Fi interface by the access point router, and then test connectivity by, for example, pinging another device on the local network or pinging a DNS server.

```
uart:~$
[00:00:00.357,086] <inf> wifi_nrf: Firmware (v1.2.8-1) booted successfully
[00:00:00.516,204] <inf> fs_nvs: 6 Sectors of 4096 bytes
[00:00:00.516,235] <inf> fs_nvs: alloc wra: 0, fe8
[00:00:00.516,235] <inf> fs_nvs: data wra: 0, 0
*** Booting Zephyr OS build v3.3.99-ncs1-1 ***
Starting nrf7002dk_nrf7001_nrf5340_cpuapp with CPU
frequency: 128 MHz
[00:00:00.516,662] <inf> wpa_supp: Successfully initialized
wpa_supplicant
uart:~$
```

```
uart:~$ wifi connect BTBHub6-35MR passphrase
Connection requested
[00:05:39.711,303] <inf> wpa_supp: wlan0: CTRL-EVENT-DSCP-POLICY clear_all
[00:05:41.388,397] <inf> wpa_supp: wlan0: SME: Trying to authenticate with e8:ad:6e:e0:81:22 (SSID='BTBHub6-35MR' freq=2462 MHz)
[00:05:41.391,326] <inf> wifi_nrf: wifi_nrf_wpa_supp_authenticate:Authentication request sent successfully
[00:05:41.652,191] <inf> wpa_supp: wlan0: Trying to Associate with e8:ad:6e:e0:81:22 (SSID='BTBHub6-35MR' freq=2462 MHz)
[00:05:41.657,806] <inf> wifi_nrf: wifi_nrf_wpa_supp_associate:Association request sent successfully
[00:05:41.673,492] <inf> wpa_supp: wlan0: Associated with e8:ad:6e:e0:81:22
[00:05:41.673,553] <inf> wpa_supp: wlan0: CTRL-EVENT-SUBNET-STATUS-UPDATE status=0
Connected
[00:05:42.694,183] <inf> wpa_supp: wlan0: WPA: Key negotiation completed with e8:ad:6e:e0:81:22 [PTK=CCMP GTK=CCMP]
[00:05:42.694,305] <inf> wpa_supp: wlan0: CTRL-EVENT-CONNECTED - Connection to e8:ad:6e:e0:81:22 completed [id=0 id_str=]
[00:05:49.830,993] <inf> net_dhcpv4: Received: 192.168.1.87
uart:~$ wifi status
Status: successful
======================
State: COMPLETED
Interface Mode: STATION
Link Mode: WIFI 4 (802.11n/HT)
SSID: BTBHub6-35MR
BSSID: E8:AD:A6:E0:81:22
Band: 2.4GHz
Channel: 11
Security: WPA2-PSK
MFP: Optional
RSSI: -73
Beacon Interval: 100
DTIM: 3

TWT: Not supported
uart:~$ net ipv4

IPv4 support : enabled
IPv4 fragmentation support : disabled
Max number of IPv4 network interfaces in the system : 1

Max number of unicast IPv4 addresses per network interface : 1

Max number of multicast IPv4 addresses per network interface : 1

# IPv4 addresses for interface 1 (0x200016a8) (Ethernet)

Type State Lifetime (sec) Address
DHCP preferred 192.168.1.87/255.255.255.0

uart:~$
uart:~$ net dns google.com
Query for 'google.com' sent.
dns: 142.250.187.238
dns: All results received
uart:~$ net ping 142.250.187.238
PING 142.250.187.238
28 bytes from 142.250.187.238 to 192.168.1.87: icmp_seq=1
ttl=117 time=24 ms
