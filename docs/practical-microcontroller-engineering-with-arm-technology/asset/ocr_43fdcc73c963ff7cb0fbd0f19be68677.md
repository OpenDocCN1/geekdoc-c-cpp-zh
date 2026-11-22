| SYSDIV | DIVISOR | Frequency (BYPASS = 0) | Frequency (BYPASS = 1) | Symbolic Definition |
| :--- | :--- | :--- | :--- | :--- |
| 0x0 | +1 | Reserved | Clock source frequency/1 | SYSCTL_SYSDIV_1 |
| 0x1 | +2 | Reserved | Clock source frequency/2 | SYSCTL_SYSDIV_2 |
| 0x2 | +3 | 66.67 MHz | Clock source frequency/3 | SYSCTL_SYSDIV_3 |
| 0x3 | +4 | 50 MHz | Clock source frequency/4 | SYSCTL_SYSDIV_4 |
| 0x4 | +5 | 40 MHz | Clock source frequency/5 | SYSCTL_SYSDIV_5 |
| 0x5 | +6 | 33.33 MHz | Clock source frequency/6 | SYSCTL_SYSDIV_6 |
| 0x6 | +7 | 28.57 MHz | Clock source frequency/7 | SYSCTL_SYSDIV_7 |
| 0x7 | +8 | 25 MHz | Clock source frequency/8 | SYSCTL_SYSDIV_8 |
| 0x8 | +9 | 22.22 MHz | Clock source frequency/9 | SYSCTL_SYSDIV_9 |
| 0x9 | +10 | 20 MHz | Clock source frequency/10 | SYSCTL_SYSDIV_10 |
| 0xA | +11 | 18.18 MHz | Clock source frequency/11 | SYSCTL_SYSDIV_11 |
| 0xB | +12 | 16.67 MHz | Clock source frequency/12 | SYSCTL_SYSDIV_12 |
| 0xC | +13 | 15.38 MHz | Clock source frequency/13 | SYSCTL_SYSDIV_13 |
| 0xD | +14 | 14.29 MHz | Clock source frequency/14 | SYSCTL_SYSDIV_14 |
| 0xE | +15 | 13.33 MHz | Clock source frequency/15 | SYSCTL_SYSDIV_15 |
| 0xF | +16 | 12.5 MHz – Default | Clock source frequency/16 | SYSCTL_SYSDIV_16 |

The RCC2 provides extend fields and functions compared with the RCC register. The SYSDIV2 field in the RCC2 register is 2 bits wider than the SYSDIV field in the RCC register so that additional larger divisors up to 64 are available to allow a lower system clock frequency to be used to improve the system Deep Sleep power consumption. Table 2.16 shows how the SYSDIV2 encoding affects the system clock frequency, depending on whether the PLL is used (BYPASS2=0) or another clock source is used (BYPASS2=1). When the RCC2 is used, it will override the functions provided by the RCC register.

| SYSDIV2 | DIVISOR | Frequency (BYPASS = 0) | Frequency (BYPASS = 1) | Symbolic Definition |
| :--- | :--- | :--- | :--- | :--- |
| 0x0 | +1 | Reserved | Clock source frequency/1 | SYSCTL_SYSDIV_1 |
| 0x1 | +2 | Reserved | Clock source frequency/2 | SYSCTL_SYSDIV_2 |
| 0x2 | +3 | 66.67 MHz | Clock source frequency/3 | SYSCTL_SYSDIV_3 |
| 0x3 | +4 | 50 MHz | Clock source frequency/4 | SYSCTL_SYSDIV_4 |
| 0x4 | +5 | 40 MHz | Clock source frequency/5 | SYSCTL_SYSDIV_5 |
| ... | ... | ... | ... | ... |
| 0x9 | +10 | 20 MHz | Clock source frequency/10 | SYSCTL_SYSDIV_10 |
| ... | ... | ... | ... | ... |
| 0x3F | +64 | 3.125 MHz | Clock source frequency/64 | SYSCTL_SYSDIV_64 |