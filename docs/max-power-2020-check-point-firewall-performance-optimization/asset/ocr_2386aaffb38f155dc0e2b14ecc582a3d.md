```
[Expert@fw:0]# fwaccel stats
```

# Accelerated Path

| Name | Value | Name | Value |
|---|---|---|---|
| accel packets | 0 | accel bytes | 0 |
| conns created | 389 | conns deleted | 243 |
| C total conns | 15 | C templates | 0 |
| C TCP conns | 13 | C delayed TCP conns | 0 |
| C non TCP conns | 2 | C delayed nonTCP con | 0 |
| conns from templates | 0 | temporary conns | 131 |
| nat conns | 0 | dropped packets | 0 |
| dropped bytes | 0 | nat templates | 0 |
| port alloc templates | 0 | conns from nat tmpl | 0 |
| port alloc conns | 0 | conns auto expired | 0 |

# Accelerated VPN Path

| Name | Value | Name | Value |
|---|---|---|---|
| C crypt conns | 0 | enc bytes | 0 |
| dec bytes | 0 | ESP enc pkts | 0 |
| ESP enc err | 0 | ESP dec pkts | 0 |
| ESP dec err | 0 | ESP other err | 0 |
| AH enc pkts | 0 | AH enc err | 0 |
| AH dec pkts | 0 | AH dec err | 0 |
| AH other err | 0 | espudp enc pkts | 0 |
| espudp enc err | 0 | espudp dec pkts | 0 |
| espudp dec err | 0 | espudp other err | 0 |

Figure 9-129: Viewing IPsec VPN Acceleration Statistics

If this offloading causes a problem with some complex VPN traffic, SecureXL acceleration of of IPsec VPN traffic can be completely or partially disabled with the vpn accel command.