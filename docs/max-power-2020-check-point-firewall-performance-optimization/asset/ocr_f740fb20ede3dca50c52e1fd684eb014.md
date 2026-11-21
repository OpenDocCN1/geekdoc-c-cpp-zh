policy layer to limit bandwidth for elephant connections; doing so will force the elephant flow's traffic into the PSLXL path and degrade performance further.

Given the implementation of QoS directly in SecureXL for R80.20+, QoS and all its features are worth another look for mitigating the effects of elephant flows/heavy connections. If QoS is enabled of the firewall and suspected to be the source of a performance issue, QoS can be disabled “on the fly” for easy testing. Run command `fgate ctl etmreg off`, retest performance, then enable QoS again with the `fgate ctl etmreg on` command; the state of QoS enforcement can be checked with the `fgate stat` command.

Using QoS in conjunction with SMT is not supported in some configurations when USFW is disabled, see the following for the latest updates: sk93000: SMT (HyperThreading) Feature Guide and sk149973: How to enable USFW (User-Space Firewall) on a 23900 appliance.

# The Hunter Becomes the Hunted: DoS Attacks

At this point your investigation of intermittent firewall performance problems has made a troubling discovery: the problems are being caused by a real DoS attack and not elephant flows. Now the elephant flow hunter has become the hunted!

Prior to R80.20 there were quite a few different ways to block or limit traffic in SecureXL that were introduced over the years and it ended up becoming a bit of a mishmash. Examples of this were commands such as `sim hlqos`, `sim dropcfg`, `fw samp`, `sim erdos`, and `sim_dos ctl`. It was not always clear which of these should be used in a particular situation, and there were overlaps in functionality between some of them which added to the confusion.

Thankfully, in R80.20+ all these various SecureXL features were simplified and updated into a more clear feature set via the `fwaccel dos` and `fw sam_policy` commands. The former command is primarily responsible for blocking and blacklisting in all its various forms, while the latter command is more or less the equivalent to the older `fw samp` command and allows various rate-limiting and quota options that are efficiently enforced by SecureXL. For rate limiting functionality, it is much better to use