It was clear that a new implementation of SecureXL was needed to keep up with the security inspection demands as firewalls got bigger, and traffic flows got heavier. The R80.20 release heralded a new implementation of SecureXL that resolved all of these longstanding limitations and many others. However any significant change to such a fundamental element of Check Point firewall operations brings with it a potentially steep learning curve, and includes the potential for new issues along with behavioral changes.

Remember our stated goal in this book, which is the best solution for the vast majority of sites:

CoreXL enabled with a sufficient number of processing cores allocated to SND/IRQ, such that the RX-DRP rate is below 0.1% on all interfaces. RX ring buffers for all interfaces are set to the default. SecureXL is enabled and manages interface affinity for all interfaces in conjunction with Multi-Queue. All CPUs show at least 50% idle during the firewall's busiest period.

This goal has not changed even with the seismic SecureXL changes in R80.20+. In fact one of the more interesting behavioral changes in SecureXL for R80.20+ is that SecureXL cannot be permanently turned off. Yes, you read that correctly; SecureXL is inherent to the firewall's inspection process and cannot be permanently turned off in R80.20+. Running fwaccel off will disable acceleration for any new connections, but any existing connections that were accelerated (including VPN tunnels) will remain accelerated.

As mentioned in the last chapter, Multi-Queue is enabled by default for all firewall interfaces (except the management interface) on Gaia kernel 3.10. As such, configuring manual interface affinity is not a desirable path to start down because it introduces additional complexity in your configuration that another firewall administrator (or consultant like me) may trip over.

# Discovery

Question: Is SecureXL enabled? What types of templating are enabled?

```
fwaccel stat
```