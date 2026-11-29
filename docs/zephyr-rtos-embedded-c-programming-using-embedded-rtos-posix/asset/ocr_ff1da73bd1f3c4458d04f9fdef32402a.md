The output display in Figure 3-24 shows, schematically, a basic RISC-V machine that emulates a MiV system.

```
(machine=0) machine LoadPlatformDescription @platforms/cpus/miv.repl
(machine=0) peripherals
Available peripherals:
gpio0 (0x10012000, 0x10012FFF)
— client (CoreLevelInterruptor)
<0x40000000, 0x4040BFFF>
— cpu (RISCV)
Slot: 0
— ddr (MappedMemory)
<0x80000000, 0x8B3FFFFFFF>
— flash (MappedMemory)
<0x00000000, 0x0003FFFF>
— gpioInputs (MiV-GpioDTIO)
0x67802000, 0x6780263A)
— gpioOutputs (MiV-GpioDTIO)
0x67805000, 0x6780563A)
— plic (PlatformLevelInterruptController)
<0x40000000, 0x43FFFFFF>
— timer0 (MiV-CoreTimer)
<0x67800000, 0x6780041B>
— timer1 (MiV-CoreTimer)
<0x67800400, 0x6780041B>
— uart (MiV-CoreUART)
<0x76801000, 0x76801017>
```

Figure 3-24. A basic RISC-V machine that emulates a MiV system

# Emulators vs. Simulators

Emulators are not the same thing as simulators. A good way of distinguishing between the two is to imagine a car simulator or flight simulator. If the car or flight simulator could actually carry the user from place to place, it would be an emulator.

Real-world complex application development may involve part simulation and part emulation, for instance, emulating a microcontroller core, but simulating peripherals and sensors or communications links (see Table 3-4).