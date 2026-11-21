```
Switch0#show run interface FastEthernet 0/1
Building configuration...
Current configuration : 136 bytes
!
interface FastEthernet0/1
switchport access vlan 11
switchport mode access
spanning-tree portfast
end
```

# Figure 2-27: Checking Portfast Setting on Cisco

Generally speaking, portfast should be set on all switch ports the firewall is attached to, especially if the firewall is in a High Availability (HA) cluster. Failure to set portfast on switch ports attached to a firewall cluster may cause a 12-15 second network outage every time a failover occurs from one cluster member to another. These so-called “slow” failovers are explored further in Chapter 5.