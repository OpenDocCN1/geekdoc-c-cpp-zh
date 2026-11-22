![](bbox=[0.1, 0.1, 0.82, 0.16])

# Figure 12.2. The bit configuration of the MPUCTRL register.

The bit configuration of this register is shown in Figure 12.2. The bit function of this register is shown in Table 12.1. This register can only be accessed from the privileged mode, and these three bits are readable and writable.

When using this register to enable or disable the MPU, the following points should be noted:

+   - When the ENABLE and the PRIVDEFE N bits are both set:
+     - For privileged accesses, the default memory map is as described in Figure 6.14 in Chapter 6.
+     - Any access by privileged software that does not address an enabled memory region behaves as defined by the default memory map.
+     - Any access by unprivileged software that does not address an enabled memory region causes a memory management fault.
+   - Execute Never (XN) and Strongly Ordered rules always apply to the System Control Space regardless of the value of the ENABLE bit.
+   - When the ENABLE bit is set, at least one region of the memory map must be enabled for the system to function unless the PRIVDEFE N bit is set. If the PRIVDEFE N bit is set and no regions are enabled, then only privileged software can operate.
+   - When the ENABLE bit is clear, the system uses the default memory map, which has the same memory attributes as if the MPU is not implemented. The default memory map applies to accesses from both privileged and unprivileged software.
+   - When the MPU is enabled, accesses to the System Control Space and vector table are always permitted. Other areas are accessible based on regions and whether the PRIVDEFE N is set.

# Table 12.1. Bit value and its function for MPUCTRL register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:3 | Reserved | 0x00 | Reserved |
| 2 | PRIVDEFE N | 0 | MPU Default Region:
This bit enables software to access the default memory map.
0: If the MPU is enabled, this bit disables use of the default memory map. Any memory access to a location not covered by any enabled region causes a fault.
1: If the MPU is enabled, this bit enables use of the default memory map as a background region for privileged software accesses.
When this bit is set, the background region acts as if it is region number -1. Any region that is defined and enabled has priority over this default map. If the MPU is disabled, the processor ignores this bit. |
| 1 | HFNMIENA | 0 | MPU Enabled During Faults:
This bit controls the operation of the MPU during hard fault, NMI, and FAULTMASK handlers.
0: The MPU is disabled during hard fault, NMI, and FAULTMASK handlers, regardless of the value of the ENABLE bit.
1: The MPU is enabled during hard fault, NMI, and FAULTMASK handlers.
When the MPU is disabled and this bit is set, the resulting behavior is unpredictable. |
| 0 | ENABLE | 0 | MPU Enable:
0: The MPU is disabled. 1: The MPU is enabled.
When the MPU is disabled and the HFNMIENA bit is set, the behavior is unpredictable. |