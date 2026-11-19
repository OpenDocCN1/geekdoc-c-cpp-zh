PLUS or `tx_application_define()` on ThreadX. This greatly enhances IDA Pro's auto-analysis.

Qualcomm's firmware files are in standard Executable and Linkable Format (ELF); you do not need a custom IDA Pro loader module to load them.

# Application/Baseband Processor Interface

If you look closely at the connection between the baseband processor and the application processor, it becomes clear that talking to the AT command interpreter doesn't happen directly over a serial line, but rather that many things are multiplexed over either a serial line (Infineon-based chips) or over USB (Qualcomm). For the Infineon basebands, the multiplexing is done in a kernel extension `com.apple.driver.AppleSerialMultiplexer` according to 3GPP 27.007. For Qualcomm baseband processors, a Qualcomm proprietary protocol called Qualcomm MSM Interface (QMI) is used. Source code for an implementation of QMI exists in the Linux kernel fork for the MSM platform created by the CodeAurora Forum (https://www.codeaurora.org/contribute/projects/qkernel).

# Stack Traces and Baseband Core Dumps

For analyzing vulnerabilities — and more importantly, for actually exploiting them — it is extremely useful to have some visibility of the state of the system at the time of the crash and, if possible, at run time.

For iOS devices with an Infineon baseband, you can use the `AT+XLOG` command to obtain a log of baseband crashes and their stack traces. Even better, on the X-Gold chips there's a way to trigger a core dump of the baseband memory without actually needing to exploit a bug first. To do this, you first need to enable the functionality, which you can do with a special dial string through the Phone dialer (this is parsed by CommCenter). By calling the number `*5005*CORES#`, you can enable the core dump functionality (`#5005*27673#` turns it off again and `*5005*27673#` shows the status of the setting). Using minicom, you can send the AT command `AT+XLOG=4` to the baseband to trigger an exception; this will cause the baseband memory to be dumped. This dump is segmented by memory region and will be stored in a directory of the form `log-bb-yyyy-mm-dd-hh-mm-ss-cd` in `/var/wireless/Library/Logs/CrashReporter/Baseband`.

```
# cd /var/wireless/Library/Logs/CrashReporter/Baseband
/log-bb-2012-01-17-11-36-07-cd
# ls -l
total 9544
-rw-r--r-- 1 _wireless _wireless 65544 Jan 17 11:36 0x00090000.cd
-rw-r--r-- 1 _wireless _wireless 16760 Jan 17 11:39 0x00401000.cd
-rw-r--r-- 1 _wireless _wireless 262152 Jan 17 11:40 0x04ac0000.cd
-rw-r--r-- 1 _wireless _wireless 262152 Jan 17 11:40 0x04bb0000.cd
-rw-r--r-- 1 _wireless _wireless 539372 Jan 17 11:36 0x60700000.cd
```