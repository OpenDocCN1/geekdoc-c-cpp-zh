

## 用于处理 TCP/IP 服务器连接中涉及线程的线程结构池

The pool of thread structures for the connection handling threads is defined in tcp.h as a global variable array of struct k_thread type elements; here is the definition:

```
static struct k_thread
tcp4_handler_thread[CONFIG_NET_SAMPLE_NUM_HANDLERS];
static APP_BMEM bool
tcp4_handler_in_use[CONFIG_NET_SAMPLE_NUM_HANDLERS];
```

and the elements in this array are initialized so that for all valid index values

```
tcp4_handler_in_use[i] = false;
```

The code in start_tcp that deals with access permissions when CONFIG_USERSPACE is enabled has the following lines:

```
#if defined(CONFIG_NET_IPV4)
#if defined(CONFIG_USERSPACE)
    k_mem_domain_add_thread(&app_domain, tcp4_thread_id);
    for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
        k_mem_domain_add_thread(&app_domain,
                                &tcp4_handler_thread[i]);
        k_thread_access_grant(tcp4_thread_id,
                              &tcp4_handler_thread[i]);
        k_thread_access_grant(tcp4_thread_id,
                              &tcp4_handler_stack[i]);
    }
#endif
```

Having located a “free slot,” the next step is to actually use it for handling the data associated with that TCP connection. Here is the relevant piece of code, inside the function process_tcp() for carrying out the handling for an IPv4 connection.

```
slot = get_free_slot(data);
if (slot < 0) {
    LOG_ERR("Cannot accept more connections");
    close(client);
    return 0;
}
data->tcp.accepted[slot].sock = client;
LOG_INF("TCP (%s): Accepted connection", data->proto);
#if defined(CONFIG_NET_IPV4)
if (client_addr.sin_family == AF_INET) {
    tcp4_handler_in_use[slot] = true;
    k_thread_create(
    &tcp4_handler_thread[slot],
    tcp4_handler_stack[slot],
    K_THREAD_STACK_SIZEOF(tcp4_handler_stack[slot]),
    (k_thread_entry_t)handler_data,
    INT_TO_POINTER(slot), data,
    &tcp4_handler_in_use[slot],
    THREAD_PRIORITY,
    IS_ENABLED(CONFIG_USERSPACE) ? K_USER |
    K_INHERIT_PERMS : 0,
    K_NO_WAIT);
if (IS_ENABLED(CONFIG_THREAD_NAME)) {
    char name[MAX_NAME_LEN];
    snprintf(name, sizeof(name),
    "tcp4[%d]", slot);
    k_thread_name_set(&tcp4_handler_thread[slot], name);
}
}
#endif
```

The important thing to note is the dynamic creation of a thread to handle the data. The thread will terminate once the handle_data function returns.

Here is the static (hence private to tcp.h) handle_data function code. The TLS code has been omitted as it is not used in this example.

```
static void handle_data(void *ptr1, void *ptr2, void *ptr3) {
    int slot = POINTER_TO_INT(ptr1);
    struct data *data = ptr2;
    bool *in_use = ptr3;
    int offset = 0;
    int received;
    int client;
    int ret;
    client = data->tcp.accepted[slot].sock;
    do {
        received = recv(client,
            data->tcp.accepted[slot].recv_buffer
            + offset,
            sizeof(data->tcp.accepted[slot].recv_buffer) - offset,
            0);
        if (received == 0) {
            /* Connection closed */
            LOG_INF("TCP (%s): Connection closed",
            data->proto);
            break;
        } else if (received < 0) {
            /* Socket error */
            LOG_ERR("TCP (%s): Connection error %d",
            data->proto, errno);
            break;
        } else {
            atomic_add(&data->tcp.bytes_received,
            received);
        }
        offset += received;
        /* To prevent fragmentation of the response,
        reply only
        * if buffer is full or there is no more
        data to read
        */
        /* (offset ==
        sizeof(data->tcp.accepted[slot].recv_buffer) ||
        (recv(client,
        data->tcp.accepted[slot].recv_buffer
        + offset,
        sizeof(
        data->tcp.accepted[slot].recv_buffer)-offset,
        MSG_PEEK | MSG_DONTWAIT) < 0 &&
        (errno == EAGAIN || errno ==
        EWOULDBLOCK))) {
        ret = sendall(client,
        data->tcp.accepted[slot].recv_buffer,
        offset);
        if (ret < 0) {
            LOG_ERR("TCP (%s): Failed to send, "
                    "closing socket", data->proto);
            break;
        }
        LOG_DBG("TCP (%s): \
        Received and replied with %d bytes",
                data->proto, offset);
        if (++data->tcp.accepted[slot].counter %
            1000 == 0U) {
            LOG_INF("%s TCP: Sent %u packets",
                    data->proto,
                    data->tcp.accepted[slot].
                    counter);
        }
            offset = 0;
        }
    } while (true);
    *in_use = false;
    (void)close(client);
    data->tcp.accepted[slot].sock = -1;
}
```

The TCP server-side code may look complicated, but it is quite logical and can be considered as providing an idiom for how a TCP server might be implemented.

## STM32 Nucleo-F767ZI 开发板上的回声服务器

Different target boards will present their own “quirks and idiosyncrasies” depending, for example, on whether vendor-implemented code has been fully incorporated into the Zephyr code tree or only partially incorporated. Flashing code to the board can also be an issue. For instance, STM32 Nucleo boards, typically, have ST-LINK firmware loaded into them. In order to use Segger JLink, this firmware needs to be replaced with Segger JLink firmware. With Segger JLink firmware, there may, occasionally, be licensing problems, even when attempting to work with the “free,” noncommercial use licensing provided by Segger for use on, for example, STM32 Nucleo boards. This means that, sometimes, if running into difficulties when running a command such as west flash --runner jlink, it might be necessary to flash the code using some other Segger tool, such as, for example, the Segger Ozone debug tool, which, by the way, is a really good integrated debugging tool.

Running the Python echo server udp and tcp clients will produce the following output (in the Idle IDE):

```
Python 3.10.6 (tags/v3.10.6:9c7b4bd, Aug 1 2022, 21:53:49)
[MSC v.1932 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license()" for more information.
= RESTART: C:\zsdk_Dec_2022\zephyrproject\vf767zi_net_prj1-python-clients\udp_client.py
Echo from UDP Server Test message number 1
Echo from UDP Server Test message number 2
Echo from UDP Server Test message number 3
Echo from UDP Server Test message number 4
Echo from UDP Server Test message number 5
Echo from UDP Server Test message number 6
Echo from UDP Server Test message number 7
Echo from UDP Server Test message number 8
Echo from UDP Server Test message number 9
```

```
= RESTART: C:/zsdk_Dec_2022/zephyrproject/f767zi_net_prj1-python-clients/tcp_client.py
Echo from TCP Server Test message number 1
Echo from TCP Server Test message number 2
Echo from TCP Server Test message number 3
Echo from TCP Server Test message number 4
Echo from TCP Server Test message number 5
Echo from TCP Server Test message number 6
Echo from TCP Server Test message number 7
Echo from TCP Server Test message number 8
Echo from TCP Server Test message number 9
```

The corresponding output in a PuTTY console will be something like the following:

```
*** Booting Zephyr OS build zephyr-v3.2.0-2577-gd46b9bd12411 ***
[00:00:00.614,000] <inf> net_config: Initializing network
[00:00:01.614,000] <inf> net_config: Waiting interface 1
(0x20022764) to be up...
[00:00:02.110,000] <inf> net_config: Interface 1 (0x20022764) coming up
[00:00:02.110,000] <inf> net_config: IPv4 address: 192.0.2.1
[00:00:02.211,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:02.212,000] <inf> net_echo_server_sample: Run echo server
[00:00:02.212,000] <inf> net_echo_server_sample: Network connected
[00:00:02.212,000] <inf> net_echo_server_sample: Starting...
[00:00:02.212,000] <inf> net_echo_server_sample: Waiting for
TCP connection on port 4242 (IPv6)...
[00:00:02.212,000] <inf> net_echo_server_sample: Waiting for
TCP connection on port 4242 (IPv4)...
[00:00:02.213,000] <inf> net_echo_server_sample: Waiting for
UDP packets on port 4242 (IPv6)...
[00:00:02.213,000] <inf> net_echo_server_sample: Waiting for
UDP packets on port 4242 (IPv4)...
[00:00:29.570,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.582,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.588,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.593,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.597,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.602,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.608,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.613,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:00:29.619,000] <dbg> net_echo_server_sample: process_udp:
(udp4): UDP (IPv4): Received and replied with 21 bytes
[00:01:02.213,000] <inf> net_echo_server_sample: IPv4 UDP:
Received 3 B/sec
[00:01:19.815,000] <inf> net_echo_server_sample: TCP (IPv4):
Accepted connection
```

