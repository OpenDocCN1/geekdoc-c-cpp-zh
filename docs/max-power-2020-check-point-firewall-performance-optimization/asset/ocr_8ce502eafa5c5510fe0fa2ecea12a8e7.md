# SecureXL Blacklist

In some situations you may want to “blacklist” an IP address and have all its traffic efficiently dropped by SecureXL, until you manually remove it. Using the SecureXL Blacklist is by far the most efficient way to drop all traffic from a single IP address. Introduced in R80.20 as more or less a replacement for manually added drop templates is the fwaccel dos blacklist command:

```
[Expert@FW:0]# fwaccel dos blacklist
Missing arguments
Usage: fwaccel dos blacklist CMD [CMD...]
```

Interface to the IP blacklist in SecureXL.

+   Commands:
+   - -a addr - Add IPs to the blacklist
+   - -d addr - Delete IPs from the blacklist
+   - -s - Show the blacklist
+   - -F - Flush all IPs from the blacklist

Figure 12-170: SecureXL DoS Blacklist Options

Additions to the blacklist take effect immediately but will not survive a reboot. Enforcement of existing blacklists can be toggled in real-time with the fwaccel dos config set --disable-blacklists and fwaccel dos config set --enable-blacklists commands.