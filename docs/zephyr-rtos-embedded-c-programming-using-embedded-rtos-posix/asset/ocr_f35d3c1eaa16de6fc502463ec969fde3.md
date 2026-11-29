![](bbox=[0.2, 0.12, 0.75, 0.35])

# Figure 10-13. Renode Hello World for the nRF52840 DK board

Clicking the Peripherals tab provides information about the various device peripherals that are supported in the Renode emulation.

| Software | Hardware | Peripherals |
|---|---|---|
| 0x40027000-0x40028000 usbd | usb | Nordic nrf-usbd |
| 0x40028000-0x40029000 qspi | flash-controller | Nordic nrf-qspi |
| 0x4002f000-0x40030000 spi3 | spi | Nordic nrf-spim |
| 0x50000000-0x50000500 gpio0 | gpio | Nordic nrf-gpio |
| 0x50000300-0x50000800 gpio1 | gpio | Nordic nrf-gpio |
| 0x5002a000-0x5002b000 cryptocell | crypto | Nordic nrf-cc310 |
| 0x5021b000-0x5022c000 cryptocell310 | crypto | ARM cryptocell-310 |
| 0x4000e100-0x4000ed00 nvic | interrupt-controller | ARM v7m-nvic |

# Figure 10-14. Renode – supported emulated peripherals available in simulation