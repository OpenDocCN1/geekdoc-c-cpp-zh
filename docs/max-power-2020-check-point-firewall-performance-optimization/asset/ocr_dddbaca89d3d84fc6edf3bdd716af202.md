# Firewall Hardware Health Check

Hardware problems can severely impact firewall performance in ways you aren't expecting. Run this command on the firewall: `cpsstat -f sensors os`. You'll see output like this:

```
[Expert@firewall:0]# cpsstat -f sensors os
```

| Name | Value|Unit | Type | Status |
|---|---|---|---|---|
| CPU 2 Temp | 87 | degrees C | Temperature | 1 |
| M/B Temp | 29 | degrees C | Temperature | 0 |
| CPU 1 Temp | 42 | degrees C | Temperature | 0 |

| Name | Value|Unit|Type|Status |
|---|---|---|---|---|
| Case Fan 2 | 1985 | RPM | Fan | 0 |
| Case Fan 3 | 2033 | RPM | Fan | 0 |
| CPU 2 Fan | 0 | RPM | Fan | 1 |
| CPU 1 Fan | 6026 | RPM | Fan | 0 |
| Case Fan 1 | 2008 | RPM | Fan | 0 |

Figure 2-23: Checking Temperatures and Fan Speeds with cpsstat

See the problem? CPU #2's fan has failed, and as a result it is running extremely hot. The CPU is almost certainly being throttled to a lower clock speed so it doesn't literally burst into flames. This may seem like a bizarre corner case, but I have seen it numerous times in the field. Obviously a RMA for the firewall is in order, but do not attempt to open the case of your Check Point appliance to reseat the CPU fan cable, as doing so may void the firewall's warranty. Hardware health information is also available in