match to occur, and therefore resulting in the event being missed. The MTU2 eliminates this problem using TGRD as a buffer register for TGRB. The contents of TGRD are copied to TGRB once per PWM period.

As the sine wave generation is independent of the RTOS and is interrupt driven, it will continue to output the sine wave while the program is running.

+   **F7-4(4)** The sine wave frequency is determined by either the position of the potentiometer on the YRDKRX62N or, by a “slider” object in µC/Probe. AppFreqSetpointSel is a variable that is mapped to a “switch” object in µC/Probe. AppFreqSetpointHz is determined by AppTaskStart(), which runs 4 times per second.

+   **F7-4(5)** When AppFreqSetpointSel is set to 0 (the default value), the sine wave frequency is determined by the position of the potentiometer on the YRDKRX62N. The position of the potentiometer is actually read using one of the ADC channels of the RX62N. The ADC value is scaled in AppTaskStart().

+   **F7-4(6)** When AppFreqSetpointSel is set to 1, the sine wave frequency is determined by a slider object in µC/Probe. The slider object is mapped to AppFreqSetpointProbeHz which then gets copied to AppFreqSetpointHz.

+   **F7-4(7)** AppPWM_ISR() computes the new value to load into the “B” register of the MTU2 channel 2. The “B” register establishes the duty cycle of the PWM.