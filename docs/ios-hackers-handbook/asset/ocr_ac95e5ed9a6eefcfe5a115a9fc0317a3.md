the codebase of the iPhone 2G is much smaller and hence a clean IDB can be obtained much more quickly than for the iPhone 4. Second, for the iPhone 4, this bug has been patched and no known ways exist to downgrade the baseband firmware to a vulnerable version. Contrast this to the case of the iPhone 2G where firmware is completely malleable due to implementation failures in the security checks performed by the bootloader. This means that you can buy any old second-hand iPhone 2G and get your hands dirty in baseband hacking with a publicly known vulnerability; no fear that you've bought a version with the wrong baseband firmware revision, and no lost time and money due to accidental upgrades.

A TMSI REALLOCATION COMMAND with the length of the TMSI extended to 64 bytes nearly triggers the bug. Figure 11.3 shows a GSM layer 3 message containing a TMSI REALLOCATION COMMAND that triggers the bug, displayed via the Wireshark network analyzer.

![](bbox=[0.203, 0.383, 0.832, 0.742])

Figure 11.3: Malicious TMSI REALLOCATION COMMAND dissected with Wireshark

> **NOTE** TMSIs smaller than 64 bytes do not cause a crash, at least on the iPhone 2G.

Unfortunately, the message cannot be directly created with an unmodified version of 11ibmich. As with standards-compliant implementations of the GSM