# Table 4: Recommended Core Allocations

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

+   - There must be a minimum of two IPv6 Firewall Worker instances allocated if IPv6 is enabled on the firewall