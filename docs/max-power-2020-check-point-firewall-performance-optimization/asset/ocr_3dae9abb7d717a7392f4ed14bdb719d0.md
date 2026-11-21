```
[Expert@FW]# fw ctl multik gconn
Default:
| Segm | Src IP | S.port | Dst IP | D.port | Proto | Flags | PP | Ref | Cnt |(0/| Instl |
| 1 | 4.2.2.2 | 53 | 192.0.2.222 | 47690 | 17 | FP | ... | No | 0/0 | 2 |
| 1 | 192.0.2.222 | 53784 | 4.2.2.2 | 53 | 17 | FP | ... | No | 0/0 | 3 |
| 1 | 8.8.8.8 | 53 | 172.31.128.236 | 47366 | 17 | FP | ... | No | 0/0 | 2 |
| 1 | 4.2.2.2 | 53 | 192.0.2.222 | 53784 | 17 | FP | ... | No | 0/0 | 3 |
| 0 | 192.0.2.1 | 61695 | 192.0.2.222 | 22 | 6 | FP | ... | No | 0/0 | 4 |
| 1 | 172.31.128.236 | 57925 | 8.8.8.8 | 53 | 17 | FP | ... | No | 0/0 | 0 |
| 0 | 172.31.128.236 | 47698 | 4.2.2.2 | 0 | 1 | FP | ... | No | 0/0 | 0 |
| 1 | 192.0.2.222 | 47690 | 4.2.2.2 | 53 | 17 | FP | ... | No | 0/0 | 2 |
```

Figure 12-163: Viewing CoreXL Global Connections Table - fw ctl multik gconn

# Hunting Down Elephant Flows (USFW Enabled)

I regret to inform you that the hunt for elephant flows is much more difficult with USFW enabled. Once again I cannot ever recommend changing the state of USFW from its default value (whatever that happens to be) without first consulting the Check Point TAC. Specifically, disabling USFW for the sole purpose of obtaining access to the hunting tools demonstrated in the last section is probably not a good idea and is likely to cause other issues. As will become obvious, the elephant flow hunting tools available to us with USFW enabled are quite limited.

# Diagnosing Elephant Flows (USFW Enabled)

Suppose once again that the Firewall Worker instance that is over-utilized is #0 and we want to see the most resource-hogging connections currently executing on that instance. Essentially we will have to grab a capture of all connections currently being processed on that instance then feed it to a special tool called connstat. Another parallel technique we can use is taking a packet capture with fw monitor on the saturated Firewall Worker instance, then feeding the results to a special tool called CPMonitor. So our hunt would look like this: