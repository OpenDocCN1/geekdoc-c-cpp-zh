It can be found from Figure 5.6 that PRI0 is a group 0 priority register with four segments:

+   1. Segment 1 — Bits 7~5: GPIO Port A interrupt priority level control.
+   2. Segment 2 — Bits 15~13: GPIO Port B interrupts priority level control.
+   3. Segment 3 — Bits 23~21: GPIO Port C interrupts priority level control.
+   4. Segment 4 — Bits 31~29: GPIO Port D interrupts priority level control.

Table 5.10 shows the relationship between each interrupt, its handler, and its priority bits.

When using Table 5.10 to build the user's program to access NVIC registers directly to configure and set up related exceptions and interrupts, the following points should be noted:

+   1. The third column in Table 5.10 lists the interrupt numbers or IRQ numbers for all interrupts. Note that the interrupts that have IRQ numbers 0~3 (GPIO Ports A~D) are controlled by the same priority level register (group 0) NVIC_PRI0, and this means that each group n register NVIC_PRI_n can control up to 4 peripherals (priority levels) with the interrupt numbers from 4n to (4n + 3). This relationship is shown in Table 5.11. The related priority bits filed for each PRI_n are shown in column 6 on Table 5.10. These IRQ numbers are closely related to the associated peripherals to be enabled by using five NVIC Interrupt Enable Registers, NVIC_EN0_R~NVIC_EN4_R. These registers are similar to those Interrupt Set Enable Registers NVIC→ISER[] defined in the CMIS Core macros in Table 5.3. Table 5.13 shows the relationship between each bit on these five registers and each related peripheral to be enabled.
+   
+   2. The fifth column lists the macro or symbolic definition for each NVIC Priority Register for the related interrupt that is associated with each interrupt handler in column 4. Each NVIC Priority Register (NVIC_PRI_n_R) is a 32-bit register. Table 5.12 shows most popular Priority Registers used in the TM4C123GH6PM system. For example, the Priority Register NVIC_PRI0_R corresponds to the peripherals that have interrupts from GPIO Port A~Port D. If bit 4~0 = 0~3, it means that Table 5.10 has 4 peripherals, 4 GPIO Ports A~Port D, have interrupts from Table 5.10. Therefore, the priority levels of these 4 Ports should be configured by using the same priority register, NVIC_PRI0_R, which is: bits 31~29 define the priority levels for the GPIO Port D, and bits 23~21 define the priority levels for the GPIO Port C, and so on. Do not be confused about the address shown in the first column in Table 5.10, which is only for the handler's vector address, not for the Priority Register's address.
+   
+   3. The first column lists the vector locations for related interrupts in the Vector Table. Each vector is a 32-byte entry address of the related interrupt handler and takes 4 bytes in the on-chip memory space.
+   
+   4. Corresponding to each vector location in column 1, the related interrupt handler's name defined in the Startup_TM4C123.s file is shown in column 4. The users are highly recommended to use these handler's names defined in this startup file in their program without any modifications. Of course, you can change these handlers' names (statically or dynamically) to meet the needs of your special applications. However, the name you changed in this startup file must be identical to the name you used in your program.

Table 5.11 shows the relationship for each group number (n) on priority register, the related priority bit-field, and IRQ number. The macro NVIC_PRn_R is defined by the