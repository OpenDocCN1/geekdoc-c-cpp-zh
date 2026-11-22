# Table 7.11. Bit value and its function for the ADCPSSI register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31 | GSYNC | 0x0 | Global Synchronization<br>0 : The sampling has been initiated.<br>1 : Initiates sampling in multiple ADC modules at the same time.<br>Any ADC module that has been initialized by setting an SSn bit and the SYNCWAIT bit starts sampling once this bit is set to 1. |
| 30:28 | Reserved | 0x0 | Reserved |
| 27 | SYNCWAIT | 0x0 | Synchronization Wait<br>0 : Sampling begins when a sample sequence has been initiated (no waiting).<br>1 : Allows the sample sequences to be initiated, but delays sampling until the GSYNC bit is set. |
| 26:4 | Reserved | 0x0 | Reserved |
| 3 | SS3 | 0x0 | SS3 Initiate<br>0 : No effect.<br>1 : Begin sampling on SS3, if the sequencer is enabled in the ADCACTSS register. |
| 2 | SS2 | 0x0 | SS2 Initiate<br>0 : No effect.<br>1 : Begin sampling on SS2, if the sequencer is enabled in the ADCACTSS register. |
| 1 | SS1 | 0x0 | SS1 Initiate<br>0 : No effect.<br>1 : Begin sampling on SS1, if the sequencer is enabled in the ADCACTSS register. |
| 0 | SS0 | 0x0 | SS0 Initiate<br>0 : No effect.<br>1 : Begin sampling on SS0, if the sequencer is enabled in the ADCACTSS register. |

be set along with the SYNCWAIT bit. Additional ADC modules should then be configured following the same procedure. Once the final ADC module is configured, its ADCPSSI register should be written with the appropriate SS bits set along with the GSYNC bit. All of the ADC modules then begin concurrent sampling according to their configuration.

It can be found from Table 7.11 that the bits GSYNC (bit 31) and SYNCWAIT (bit 27) in this register take effects only when the multiple sample sequences are initiated synchronously. If only single sample sequencer or multiple sample sequencers are initiated at different times or nonsynchronously, you do not need to touch these two bits at all. To initiate any sample sequencer SSn, just set the associated SSn bit to 1 and leave the bits GSYNC and SYNCWAIT as 0.

# 7.5.3.2.5 ADC Sample Sequencer Result FIFO (ADCSSFIFOn) Register

There are four ADCSSFIFOn registers (n = 0 ~ 3) available in the ADC FIFO block shown in Figure 7.8. Each ADCSSFIFO register is a 32-bit register and matched to a sample sequencer. ADCSSFIFO0 is for SS0, ADCSSFIFO1 is for SS1, and so on. These ADCSSFIFO registers are used to store the ADC conversion results, and reads of these registers return conversion result data in the order sample 0, sample 1, and so on, until the FIFO is empty. Because the ADC module contains a 12-bit Analog-To-Digital converter,