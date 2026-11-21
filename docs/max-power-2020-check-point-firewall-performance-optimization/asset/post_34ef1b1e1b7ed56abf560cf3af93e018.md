
## Process Affinities

Manual process affinities (i.e. specifying which cores that firewall daemon processes are allowed to use) were relegated to an appendix in the second edition of this book. In regards to process affinities (i.e. what cores Check Point processes are allowed to run on), run fw ctl affinity -l -r:

```
[Expert@gw-34149F:0]# fw ctl affinity -l -r
CPU 0: eth0 eth1
CPU 1: fw_5
mpdaemon fwd cprid cpd
CPU 2: fw_3
mpdaemon fwd cprid cpd
CPU 3: fw_1
mpdaemon fwd cprid cpd
CPU 4:
CPU 5: fw_4
mpdaemon fwd cprid cpd
CPU 6: fw_2
mpdaemon fwd cprid cpd
CPU 7: fw_0
mpdaemon fwd cprid cpd
ALL:
```

Figure 6-65: Viewing Core Affinities with fw ctl affinity -l -r

In R80.10+ all firewall processes are only allowed to execute on a core dedicated to Firewall Worker instances. Physical cores dedicated to SND/IRQ functions will never have processes execute on them in this case.

These process affinities are to keep the CPU fast caches as “hot” as possible for the SND/IRQ cores; this permits the relatively small SND/IRQ routines to take up increased residence in the CPU fast caches, and not have those CPU fast caches get constantly trashed by some wayward process looking for an open CPU. But just how “hot” can those fast caches get? The 13000 series and higher models of Check Point firewall appliances have at least 20MB of what Intel calls “SmartCache”, which is essentially Layer2/Layer3 cache that is accessible to all cores. For comparison here is a table showing the resident memory size of the various R80.30 kernel drivers used for firewall traffic inspection in the kernel:

| Function | Driver Name (lsmod) | Resident Code Memory Size |
|---|---|---|
| SND/IRQ | simmod_X/SND<br>NET_RX_SOFTIRQ<br>NET_TX_SOFTIRQ | ~17.2 MB<br>< 1MB<br>< 1MB |
| Firewall Worker | fw_X | 45 MB per FW Worker Instance (when USFW disabled) |
| Route-based VPNs | vpnmod | 50 KB |
| VRRP HA | vrrp lkmod | 250 KB |
| IP/Net Control | ipsctlmod | 60 KB |

With 20MB or more of SmartCache available, the SND/IRQ routines can take up near-permanent residence in CPU fast cache, practically never have to wait around for access to the much slower RAM, and can’t ever have their fast cache get polluted by pesky processes. When combined with fully accelerated and templated connections via SecureXL, truly staggering firewall performance levels are achievable on today’s modern processor hardware.

## Default Core Allocations & CPU Fast Caching

We have determined that we need to add more processing cores to handle SoftIRQ processing, which is a very common performance problem. In recent years processor speed has advanced much faster than RAM access speeds; a core may end up spending a great deal of its time in a blocked state waiting for access to the much slower RAM. The answer to this blocking problem is the use of fast memory caches located very close to the core itself. To take maximum advantage of the fast memory caches, we want two adjacent cores (if SMT/Hyperthreading is disabled) or four adjacent cores (really 2 physical cores when SMT/Hyperthreading is enabled) performing the same function if at all possible. SMT/Hyperthreading is covered in depth in the next chapter.

In many Intel architectures, adjacent cores share Level 2 fast cache with each other, and sizable performance gains can be realized if the adjacent cores are serving the same function. The adjacent cores can more frequently pull their needed data from speedy Layer 2 cache, instead of waiting much longer for them to be retrieved from RAM or Level 3 cache (if present). Following this “adjacent cores” recommendation also maximizes the gains provided by a function called “prefetching” inherent in all modern processor architectures, which helps ensure that cores spend as little time as possible in a blocked state waiting for access to memory.

To underscore the gains that can be achieved with this adjacent cores technique and also trying to keep the core fast caches “hot” (i.e. continuously populated with the code and data the core needs to perform its useful work without waiting) as much as possible, consider the following: The CPU must retrieve executable code & the associated dataset into its Layer 1 (L1) cache for execution before it can begin processing. The following are approximations showing the difference between various access times for the different levels of memory storage on a system. Just for reference, a 2GHz processor has 2 billion (2,000,000,000) clock cycles per second:

- If data is in the L1 cache, the CPU can access it in about 1-2 clock cycles
- If data is in the L2 cache, the CPU can access it in about 10 clock cycles
- If data is in the L3 cache, the CPU can access it in about 50 clock cycles
- If data is in RAM, the CPU can get to it in about 100 clock cycles
- If the data must be retrieved from fixed disk storage, it will take between 100,000 and 10,000,000 clock cycles

Notice that having to access RAM takes many times longer than if the needed data was available from the core’s L2 or L3 fast cache. Needless to say, it is desirable to have adjacent cores dedicated to one purpose (either SND/IRQ processing or a Firewall Worker instance) to maximize the chance that the various fast caches are “hot”, instead of waiting up to 10 times longer for RAM access. If a single core is configured to perform both SND/IRQ and Firewall Worker functions (which happens by default on a 2-core firewall), numerous L2/L3 cache “misses” will occur every time the processor switches contexts to execute the other function. The CPU must wait many times longer for the needed code and data to be retrieved from RAM before it can begin execution in the case of a cache miss. When SMT/Hyperthreading is enabled, it is very undesirable to have a single core (which appears as two logical cores to the Gaia OS) trying to perform two different functions as well.

In quite a few performance tuning and deployment scenarios I’ve faced, there are not enough CPU cores allocated to SND/IRQ functions by default. These cores continually max out under heavy load causing RX-DRPs to occur, and constraining the amount of traffic that can reach the Firewall Worker instances, which as a result are almost never as busy as the SND/IRQ cores.

## Specific Recommendations by Number of Cores

The following table contains the default core allocations “out of the box” when CoreXL is enabled, along with general guidelines that I use when deploying a new Check Point firewall. In cases where tuning adjustments are being made on an existing Check Point firewall, minimum idle percentages for the Firewall Worker cores are provided along with the same recommendations. Note that on open firewall hardware (such as a Dell or HP server), if the total number of cores exceeds the licensed number of cores, for purposes of CoreXL it will only “see” the licensed number of cores, and the remaining cores will be unusable. This behavior is covered in more detail in the upcoming “CoreXL Licensing” section.

### Table 4: Recommended Core Allocations

| Total # of Cores | Default SND/IRQ Cores | Default Firewall Worker Instances | Minimum Idle%: Firewall Worker cores to add SND/IRQ Cores | # of cores to reallocate to SND/IRQ if RX-DRP > 0.1% | Target Baseline Initial Configuration for new firewall |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 2/2 w/ CoreXL or 1/1 (CoreXL off) | 2/2 w/ CoreXL or 1/1 (CoreXL off) | 2/2 w/ CoreXL or 1/1 (CoreXL off) |
| 4 | 1 | 3 | 40% | +1 | 2/2 |
| 6 | 2 | 4 | 35% | +1 | 3/3 |
| 8 | 2 | 6 | 35% | +1 | 3/5 |
| 12 | 2 | 10 | 30% | +2 or +3* | 4/8 or 5/7* |
| 16 | 2 | 14 | 25% | +2 or +4** | 4/12 or 6/10** |
| 20 | 2 | 18 | 25% | +2 or +4** | 4/16 or 6/12** |
| 24-38 | 4 | 20 | 20% | +4 or +6*** | 8/16+**** |
| 40+ | 4 | 36+ (USFW) | 20% | +6 or +8**** | 10/30+***** |

* If 2 or more 10Gig+ interfaces are present and Firewall Worker aggregate idle is >45%, reallocate total of +3 cores to SND/IRQ
** If 2 or more 10Gig+ interfaces are present and Firewall Worker aggregate idle is >40%, reallocate total of +4 cores to SND/IRQ
*** If 4 or more 10Gig+ interfaces are present and Firewall Worker aggregate idle is >25% reallocate total of +6 cores to SND/IRQ
**** User-Space Firewall (USFW) will be enabled by default on Gaia kernel 3.10

If IPv6 is in use on the firewall, it must have its own dedicated worker instances separate from the IPv4 Firewall Worker instances. Keep the following guidelines in mind:

- There must be a minimum of two IPv6 Firewall Worker instances allocated if IPv6 is enabled on the firewall
