![](bbox=[0.3, 0.08, 0.7, 0.6])

Fig. 3. The flow chart of ISP operating

As shown in Fig. 4, we propose a new ISP architecture for ISP51. The ISP architecture consists of following units.

+   - Address Generator: Generate neighboring address to SRAM during ISP programming process.
+   - SRAM: The SRAM can be programmed in-system. This means that the user's code contained the ISP51's SRAM memory can be updated, which needn't to remove the IC from the circuit. Note that the SRAM is still volatile in the conventional sense that data is eventually lost when the memory is not powered.
+   - Multiplexers: Select the address bus and data bus from/to the mc8051 core.
+   - ISP controller: Generate control signals for ISP mechanize.
+   - Boot ROM: Boot ROM stores the boot code of ISP.