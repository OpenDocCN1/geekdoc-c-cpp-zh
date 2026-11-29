board, specific devicetree files are to be found in directories described by the patterns boards/<ARCH>/<BOARD>/<BOARD>.dts, dts/common/skeleton.dtsi, dts/<ARCH>/.../<SOC>.dtsi, and dts/bindings/.../binding.yaml.

Typically, a supported board has a BOARD.dts file describing its hardware, which includes one or more .dtsi files such as .dtsi files describing the CPU or System on Chip that Zephyr runs on, and these, in turn, may include other .dtsi files. A BOARD.dts file also describes the board's specific hardware.

Devicetree processing is outlined in the schematic in Figure 9-9 provided in the Zephyr documentation [4].

![](bbox=[0.12, 0.4, 0.88, 0.8])

Figure 9-9. Schematic outline of the devicetree processing procedures