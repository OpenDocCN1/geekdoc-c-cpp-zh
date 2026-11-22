# Table 6.13. Remapping of bit-band addresses in the SRAM alias region.

| Bit-Band Range | Bit-Band Alias Region |
| :--- | :--- |
| 0x20000000 bit[0] | 0x22000000 bit[0] |
| 0x20000000 bit[1] | 0x22000004 bit[0] |
| 0x20000000 bit[2] | 0x22000008 bit[0] |
| 0x20000000 bit[3] | 0x2200000C bit[0] |
| 0x20000000 bit[4] | 0x22000010 bit[0] |
| 0x20000000 bit[5] | 0x22000014 bit[0] |
| 0x20000000 bit[6] | 0x22000018 bit[0] |
| 0x20000000 bit[7] | 0x2200001C bit[0] |
| ...... | ...... |
| 0x20000000 bit[31] | 0x2200007C bit[0] |
| 0x20000004 bit[0] | 0x22000080 bit[0] |
| 0x20000004 bit[1] | 0x22000084 bit[0] |
| ...... | ...... |
| 0x20000004 bit[31] | 0x220000FC bit[0] |
| ...... | ...... |
| 0x200FFFFFFC bit[31] | 0x23FFFFFFC bit[0] |

# Table 6.14. Remapping of bit-band addresses in the peripheral alias region.

| Bit-Band Range | Bit-Band Alias Region |
| :--- | :--- |
| 0x40000000 bit[0] | 0x42000000 bit[0] |
| 0x40000000 bit[1] | 0x42000004 bit[0] |
| 0x40000000 bit[2] | 0x42000008 bit[0] |
| 0x40000000 bit[3] | 0x4200000C bit[0] |
| 0x40000000 bit[4] | 0x42000010 bit[0] |
| 0x40000000 bit[5] | 0x42000014 bit[0] |
| 0x40000000 bit[6] | 0x42000018 bit[0] |
| 0x40000000 bit[7] | 0x4200001C bit[0] |
| ...... | ...... |
| 0x40000000 bit[31] | 0x4200007C bit[0] |
| 0x40000004 bit[0] | 0x42000080 bit[0] |
| 0x40000004 bit[1] | 0x42000084 bit[0] |
| ...... | ...... |
| 0x40000004 bit[31] | 0x420000FC bit[0] |
| ...... | ...... |
| 0x400FFFFFFC bit[31] | 0x43FFFFFFC bit[0] |