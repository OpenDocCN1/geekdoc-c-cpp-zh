
## CHAPTER 4

### BASIC GAIA 3.10 OPTIMIZATION

> What makes a great standalone piece of hardware is not the same thing as what makes a great networking device. One can work as an essentially closed system. The other is absolutely dependent on its openness.
>
> -Douglas Rushkoff

### Background

In this chapter we will profile the CPU & memory utilization of the firewall in preparation for CoreXL/SecureXL tuning, and perform various Gaia optimizations that are independent of whether CoreXL & SecureXL are enabled or not.

An important concept is that a minimum amount of processing overhead is incurred on a per-packet level, rather than per-byte of actual data sent. A system that is processing a large number of small packets with only a few bytes in the payload of each packet, works almost as hard as a system processing the same number of packets containing the typical MTU limit of 1500 bytes of data in each packet. Clearly the overall data throughput in these two scenarios will be radically different even if the CPU load looks the same. Jumbo frames are supported by almost all Check Point firewalls and tend to be commonly deployed with the 41000-64000 series of appliances, are also sometimes deployed with the 13000-26000 series appliances, but much less often with lower models due to the wholesale network architecture changes typically required to avoid fragmentation.

## Gaia 3.10 Kernel Update

This chapter assumes your firewall is utilizing the new 3.10 (RHEL7) kernel. Most commands provided in this chapter will still work on a 2.6.18 (RHEL5) kernel firewall, but the output may look a little different. For coverage of the Gaia 2.6.18 kernel, please see Chapter 4 of the second edition of Max Power. Also note that Gaia 3.10 can no longer be run in 32-bit mode, 64-bit mode for the OS is mandatory. The Discovery and Analysis procedures in this chapter should ideally be conducted during your firewall's busiest period as determined in Chapter 1.

## Introduction: User Space Firewall (USFW)

Prior to executing any discovery commands in this chapter, you must determine whether User Space Firewall (USFW) is enabled on your firewall. Whether this feature is enabled by default depends on a variety of factors such as number of cores, Gaia kernel version, and code level. USFW was available as far back as version R80.10, but did not start being enabled by default on some firewall hardware using the Gaia 3.10 kernel until the R80.30 release. For firewalls that do not have USFW enabled, the vast majority of CPU cycles on the firewall will be consumed in kernel/system space. When USFW is enabled, many more CPU cycles will instead be expended in process/user space. This distinction will dramatically affect the interpretation of the CPU values being reported by the top command later in this chapter.

Functionally, a firewall with USFW enabled acts more or less identically to a firewall that does not have it enabled. The major difference is the location of the Firewall Worker instances (also called kernel instances or INSPECT) in the Gaia system. When USFW is disabled (which is always the default in R80.20 and earlier), the Firewall Worker instances exist in the Gaia kernel as many separate instantiations of the fwmod driver. CPU processing by the Firewall Workers shows up in various tools such as top as execution in kernel/system space (si/sy in the output of top).

However when USFW is enabled, there is only one copy of the fwmod driver loaded into the Gaia kernel, regardless of how many Firewall Workers are configured. Each individual Firewall Worker is now implemented as fwk* processes running in process/user space in the Gaia OS, and all *fwk** processes are managed by a process called *fwk_forker*. As such all processing by the Firewall Workers shows up in various tools such as *top* as execution in process/user space (*us*). USFW is essentially Check Point's Virtual System Extension (VSX) code with only one Virtual System (VS) defined. Firewall state table storage and all SecureXL processing on the SND/IRQ cores is still located in the kernel even when USFW is enabled.

On firewalls that do not have USFW enabled, there is a limit to the number of cores that can be utilized by CoreXL, due to a Linux kernel limitation that prohibits more than 2GB of code being loaded into the kernel. No more than 40 separate copies of the *fwmod* driver can be loaded due to this kernel limitation (each fwmod copy is ~48MB, and 48MB*40=1.92GB); this is where the longstanding CoreXL 40-core limit is derived from.

USFW avoids this kernel memory limit by instead implementing the Firewall Workers as *fwk** processes outside the kernel, thus allowing many more than just 40 cores to be used simultaneously. Under the USFW paradigm, accessing the Firewall Worker instances from the SND/IRQ cores now involves a trip out of the kernel which imposes a roughly 20% performance penalty, as compared to when USFW is disabled and the Firewall Workers are implemented as modules inside the kernel. For this reason, USFW is only enabled on R80.30 and higher firewalls using Gaia kernel 3.10 if the processing power from additional cores that can be accessed beyond 40 cores offsets the 20% performance penalty.

On firewalls that have 32 or less cores present (whether it is 32 physical cores or 16 cores with SMT/Hyperthreading enabled), USFW should be disabled for better firewall performance. If there are 32 or less cores present and USFW is enabled on your firewall, I'd recommend engaging with the Check Point TAC to determine why USFW is enabled before attempting to disable it.

## USFW: Discovery

**Question: Is USFW enabled on my firewall?**

Answer: Run the `lsmod` command and see the following screenshot for interpretation of the results on an 8-core firewall with the default 2/6 CoreXL split:

```
[Expert@FW:0]# lsmod
Module                  Size
vrrp_lkmmmod            299136
8021q                   56592
vmmemctl                44456
button                  40480
bfd_lkmmmod             187648
adpmod                  14107144
wrpmod                  43648
fwmod                   48409412
simmod_0                18540592
bridge                  103528
llc                     42160
```

```
[Expert@FW:0]# lsmod
Module                  Size
vrrp_lkmmmod            299136
vmmemctl                44456
button                  40480
bfd_lkmmmod             187648
adpmod                  14107144
wrpmod                  43648
fw_5                    48409412
fw_4                    48409412
fw_3                    48409412
fw_2                    48409412
fw_1                    48409412
fw_0                    48409412
simmod_0                18540592
bridge                  103528
llc                     42160
```

Figure 4-34: Using `lsmod` to Check USFW State on an 8-core Firewall

## Software Blades Performance Impact

> Question: What software features/blades are enabled on the firewall and what is their general performance impact?

Answer: The easiest way to determine this is to open the firewall object for editing in the SmartConsole, and at the bottom of the General Properties screen on the Network Security tab, you will see a series of checkboxes. A check next to a feature indicates that it is enabled. Alternatively to obtain this information via the CLI run the enabled_blades command. Running a License Report from the SmartConsole GUI can also be used to show a handy summary of which blades are enabled on all managed gateways in a single PDF report. The License Report is accessed here:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_115_0.png)

### Figure 4-35: R80+ SmartConsole License Report

Following is a list of the available blades on the Security Gateway, and based on my experience the relative performance impact incurred by enabling each blade. For now it is sufficient for you to simply note which blades are enabled on your firewall; in later chapters we will examine how to tune and optimize the performance of these various blades.
