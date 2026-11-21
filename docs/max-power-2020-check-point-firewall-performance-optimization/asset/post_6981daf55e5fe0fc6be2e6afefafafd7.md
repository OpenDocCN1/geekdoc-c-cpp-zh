
## Make the Call: Where to Focus in this Chapter (or not)

Run the commands `fwaccel stats -s` and `enabled_blades`. If the percentage of traffic in both the CPASXL and F2F paths is below 10% each, and you don’t see the phrase “SSL_INSPECT” in the output of `enabled_blades`, there is little to gain on your firewall from the tuning adjustments covered in this chapter; your time is probably better spent elsewhere.

## Check Point Active Streaming (CPAS)

Active Streaming on a Check Point firewall processed in the CPASXL path is dramatically different from Passive Streaming implemented in the PSLXL path. The term “passive” in this context means that the stream of packets are inspected with some virtual reassembly of payload content for inspection purposes, but the connection between client and server is direct and untouched unless a prohibited entity is found in the packet stream. However when the firewall invokes active streaming for a connection, the firewall essentially acts as a transparent proxy server for the subject connection. The client or initiator of the connection believes that they are connected to the end server, when in fact they are only connected to the firewall itself. The firewall maintains a second connection from itself to the end server, and shuttles data between the two connections assuming that it passes inspection.

While active streaming of a connection is still more or less transparent to the client and server, it is much more intrusive than passive streaming and requires far more memory and processing resources than passive streaming. Keep in mind that the firewall will automatically use the more efficient passive streaming if possible, and will avoid invoking active streaming unless absolutely necessary.

Active streaming was performed inside the F2F path in R80.10 and earlier; in R80.20+ active streaming was separated from F2F and assigned its own discrete CPASXL path. The firewall features that will invoke active streaming in the CPASXL path are:

- HTTPS Inspection
- Enabling the Firewall to act as an HTTP/HTTPS Proxy
- Certain VoIP Protocols Handling (SIP, H.323, SCCP, Windows Messenger, etc.)
- Connections subject to Multi-port (mpdaemon) arbitration of port 443 access on the firewall:
- Mobile Access Blade (MAB) Remote Access VPN Connections
- Remote Access VPN Traffic Utilizing Visitor Mode (use command vpn show_tcpct to see a list of Remote Access VPN users currently utilizing Visitor Mode)
- User Check Portal
- DLP Portal
- Identity Awareness Captive Portal
- Certain IPS & Inspection Settings with Performance Impact Rating “Critical”
- In some scenarios, a certain percentage of Threat Prevention Protections with Performance Impact Rating “High”:
  - Unusual Activity – Anti-Virus (100%)
  - Mail Activity – Anti-Bot (50%)
  - Unusual Activity – Anti-Bot (39%)
  - Exploit Detection – Threat Emulation (33%)
  - Malicious Activity – Anti-Bot (6%)

## Security Server Process Space “Trips” & USFW

While the vast majority of Check Point active streaming inspection occurs inside the Firewall Worker instance in the CPASXL path, there are situations during active streaming where certain operations must be outsourced to other “helper” processes that run on the firewall. Traditionally these have been called “security server” processes by Check Point. If User-Space Firewall (USFW) is enabled on the firewall, the Firewall Worker processes are implemented as fwk* processes, so when the outsourcing (I call it a “trip”) occurs, it is simple inter-process communication with a minimum of added overhead.

However if USFW is not enabled, the Firewall Worker instances are implemented as drivers in the Gaia kernel, and the performance overhead of a “trip” to a security server in process space is much higher (usually at least 20%). Regardless of the amount of additional overhead incurred by a “trip”, it is desirable to avoid these trips through tuning adjustments if at all possible. However active streaming and process space trips tend to go hand-in-hand to some degree, so avoiding active streaming if possible is the easiest way to avoid the overhead associated with “trips”.

On firewalls that have 32 or less cores present (whether it is 32 physical cores or 16 cores with SMT/Hyperthreading enabled), USFW should be disabled. If there are 32 or less cores present and USFW is enabled on your firewall, I’d recommend engaging with the Check Point TAC to determine why USFW is enabled before attempting to disable it.

![](img/5214c9d373b0b50ce0e82c177e1d30e2_398_0.png)

> Warning: DO NOT change the activation state of User-Space Firewall (USFW) from its default without consulting Check Point TAC. As mentioned earlier in this book, whether USFW is enabled by default or not is highly dependent on your firewall hardware capabilities, Check Point code version, and Gaia kernel version.

I want to be absolutely clear right from the start: Some firewall inspection operations being performed by security server processes is not necessarily a bad thing, even with the performance impact it causes. On a firewall that has been properly sized and tuned, trips into process space are not a big deal and cause a barely noticeable degradation in performance. However on a firewall that has not been properly tuned based on the recommendations in this book, or on a firewall that is severely overloaded, the place that performance problems tend to appear initially are firewall operations that involve active streaming and/or a trip to process space.

Reading this section, you may get the impression that trips on a Check Point firewall are some kind of horrible design flaw specific to Check Point that can never be corrected. Nothing could be further from the truth. One of the best things about the Check Point firewall (and the reason a book like this could never be written for any other vendor’s firewall) is that its administrators have full access to the underlying Gaia/Linux operating system via expert mode. As a result, Check Point administrators can observe the internal workings of the firewall to whatever degree of intimacy desired, and leverage all the great Unix/Linux tools developed over the last 40+ years.

Other firewall vendors deliberately lock their administrators out of the firewall's underlying operating system, and confine them to a command shell equivalent to `clish` that only lets firewall administrators see what those vendors want them to see. Are process space trips like this happening on other vendor's firewalls? Almost certainly, but those vendors are simply not allowing you to see them (and probably a lot of other “inconvenient” things going on under the hood as well).

The vast majority of Check Point firewall processing takes place in SecureXL or a Firewall Worker instance utilizing custom code developed by Check Point. When no trips to process space are required, processing traffic completely within the SXL/F2F/QOS/PSLXL/CPASXL paths can be done at truly incredible speeds. So why does a Check Point firewall perform some of its inspection operations in processes instead of the kernel?

Many new Check Point firewall features, when first introduced, are initially implemented as processes. Over time, some or all of those functions are moved into the Firewall Worker instances for more efficient handling. The main reason this is done is to ensure stability of the firewall: if new code implemented as a process happens to crash, the kernel just cleans up the mess and the process is automatically restarted. However if that new code was to crash in a Firewall Worker inside the kernel (this assumes USFW is disabled), the entire Gaia operating system could crash and the firewall must reboot.

Some features though are never migrated into a Firewall Worker instance and remain implemented in a process indefinitely. A classic example is the handling of IKE Phase 1 and Phase 2 negotiations with a VPN peer gateway. While mainline IPsec encryption and decryption is fully handled in the kernel when USFW is not enabled, IKE negotiations are still handled by a daemon called `vpnd` on the firewall even though the IPsec VPN features have been around since the 1990s. Why?

A quirk of the IKE negotiation protocol is that a significant amount of processing (including a very computationally expensive Diffie-Hellman key calculation) occurs in IKE Phase 1 *before the VPN peer is even authenticated*. This is what I would term a “potentially unsafe” operation being undertaken by the firewall. Could the unauthenticated peer we are negotiating with have hostile intent, and be sending us
