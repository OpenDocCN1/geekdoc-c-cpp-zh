```
return;
}
k_work_reschedule(&conf.ipv4.udp.stats_print,
    K_SECONDS(STATS_
    TIMER));
while (ret == 0) {
    ret = process_udp(&conf.ipv4);
    if (ret < 0) {
        quit();
    }
}
}
```

The preceding function initializes a sockaddr_in structure by specifying the protocol member, sin_family, as AF_INET (which means IPv4). In process_udp6(), the protocol is AF_INET6 (which means IPv6). The sin_port member is initialized to the server port number (#defined as MY_PORT), with the function htons() being used to ensure that the byte ordering for sending data over IP, the network-byte-order, is correct (i.e., big-endian). The next step in udp processing is carried out by the function start_udp_proto(). The following code snippet shows the details of socket binding carried out in this function:

```
static int start_udp_proto(struct data *data,
    struct sockaddr *bind_addr, socklen_t bind_addrlen) {
    int ret;
    data->udp.sock = socket(bind_addr->sa_family,
        SOCK_DGRAM, IPPROTO_UDP);
    if (data->udp.sock < 0) {
        NET_ERR("Failed to create UDP socket (%s):
        %d", data->proto, errno);
        return -errno;
    }
}
```