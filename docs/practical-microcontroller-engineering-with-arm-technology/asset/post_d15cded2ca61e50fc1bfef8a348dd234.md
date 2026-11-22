
to an ADC input channel, the corresponding bit in this register must be cleared to 0 to enable that bit (pin) to work as an input pin.

## 7.5.3.13 GPIO Analog Mode Select (GPIOAMSEL) Register

The GPIOAMSEL register controls isolation circuits to the analog side of a unified I/O pad. Because the GPIO Ports may be driven by a 5V voltage source and this may cause some effects to the analog operation, the analog circuitry requires isolation from the pins when they are not used in their analog function.

Each bit of this register controls the isolation circuitry for the corresponding GPIO signal. A functional block diagram and bit fields of this register are shown in Figure 7.11.

Each GPIO Port has a separate GPIOAMSEL register with a different memory mapping address. All of these addresses for each GPIO Port are also shown in Figure 7.11.

Only the lowest 8 bits (AMSEL bits) are used for this register, although this is a 32-bit register. Each bit corresponds to a GPIO Port pin. If a pin is to be worked as an analog input pin to connect to an ADC input channel, the corresponding bit in this register must be set to 1 to disable the analog isolation circuits to enable the selected pin to work as analog input pin.

## 7.5.3.2 Sample Sequencer Controls and Their Control Registers

As we discussed in Section 7.5.2, each ADC module contains four sample sequencers, SS0~SS3. These sample sequencers can be programmed to pre-define the way and the function for each sample via some registers in the related Sample Sequencer n block. Each sample can be obtained from different input sources in different channels.

In fact, the sampling control and data capture is handled by the sample sequencers. All of the sequencers are identical in implementation except for the number of samples that can be captured and the depth of the FIFO. Table 7.4 shows the number of samples that each sequencer can capture and its corresponding FIFO depth. Each sample that is captured is stored in the FIFO. In this implementation, each FIFO entry is a 32-bit word, with only the lower 12 bits containing the conversion result.

### Table 7.4. Samples and FIFO depth of sequencer.

| Sequencer | Number of Samples | Depth of FIFO |
|---|---|---|
| SS3 | 1 | 1 |
| SS2 | 4 | 4 |
| SS1 | 4 | 4 |
| SS0 | 8 | 8 |

The SS0 has the most number of samples, 8 samples, but the SS3 has the smallest number of samples, only 1 sample, can be collected and stored in that sequencer.

Before each sample sequencer can be implemented to capture any sample data, it must be configured first to define the way and the function for each sample to be collected since each sample in a sample sequencer can be individually programmed to determine:

- 1. From which input channel or GPIO pin is this sample should be collected?
- 2. Is this sample collected from a GPIO pin or from the ADC temperature sensor?
- 3. Can this sample trigger an interrupt when it is collected?
- 4. Is this sample the last sample in this sequence?
- 5. Is this sample collected in single-end mode or differential-input mode?
- 6. How and when should we enable and disable a sample sequencer?
- 7. How do we check the ADC working status? Is it busy or idle?
- 8. How do we initiate a sample sequencer to begin to work if all configurations are done?
- 9. How and from where do we get the conversion results when an ADC job is done?

In order to answer these questions, we need to have a closer look at related control registers in the Sample Sequencer n block and Control/Status block shown in Figure 7.8 since each sample sequencer is controlled and managed by these registers in those blocks.

In the following sections we will discuss these registers one by one based on the order of the questions listed above. Since the bit fields are different for each sample sequencer, we will discuss them separately.

### 7.5.3.2.1 ADC Sample Sequencer Input Multiplexer Select (ADCSSMUXn) Register

For all four sample sequencers, SS0~SS3, each sample sequencer has an ADCSSMUXn (n = 0~3) register. We need to discuss them one by one separately. First let’s take a look at an ADCSSMUX0 register that is working for an SS0 sample sequencer.

The memory mapping addresses are: for ADC0, 0x40038040; for ADC1, 0x40039040.

The bit-field values for this register are shown in Figure 7.12. The bit-field value and related function of this register is shown in Table 7.5.

This register defines the analog input pin configuration for each sample in a sequence executed with Sample Sequencer 0. This register is 32 bits wide and contains information for 8 possible samples.

Since 8 samples can be collected by this SS0, this 32-bit register is divided into 8 nibbles and each nibble contains 4 bits, MUXn, and it can be used to define an analog input channel from which the sample can be collected.

![](img/29c1e26d256d271a32813b5132218e81_487_0.png)

Figure 7.12. The bit fields for the ADCSSMUX0 register. (Reprinted with the permission of the Texas Instruments Incorporated.)

### Table 7.5. Bit value and its function for ADCSSMUX0 register.

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31:28 | MUX7 | 0x0 | The 8th sample input channel select. This nibble is used to select the input channel number for the 8th sample. For example, 0x0 is for AIN0, 0x1 for AIN1, and so on. |
| 27:24 | MUX6 | 0x0 | The 7th sample input channel select. This nibble is used to select the input channel number for the 7th sample. |
| 23:20 | MUX5 | 0x0 | The 6th sample input channel select. This nibble is used to select the input channel number for the 6th sample. |
| 19:16 | MUX4 | 0x0 | The 5th sample input channel select. This nibble is used to select the input channel number for the 5th sample. |
| 15:12 | MUX3 | 0x0 | The 4th sample input channel select. This nibble is used to select the input channel number for the 4th sample. |
| 11:8 | MUX2 | 0x0 | The 3rd sample input channel select. This nibble is used to select the input channel number for the 3rd sample. |
| 7:4 | MUX1 | 0x0 | The 2nd sample input channel select. This nibble is used to select the input channel number for the 2nd sample. |
| 3:0 | MUX0 | 0x0 | The 1st sample input channel select. This nibble is used to select the input channel number for the 1st sample. |

The n attached after each MUX represents the order number of samples to be collected. This definition provides a flexibility to enable each sample to be collected from the different input channels. From MUX0~MUX7, 8 samples are defined.

The ADCSSMUX1 and the ADCSSMUX2 registers are used for SS1 and SS2 sample sequencers. Since these two sample sequencers can collect up to 4 samples, both ADCSSMUX registers only use lower 16 bits to form 4 nibbles to define input channels for those 4 samples.

The memory mapping addresses for these two registers are:

- For ADC0: ADCSSMUX1 (0x40038060), ADCSSMUX2 (0x40038080).
- For ADC1: ADCSSMUX1 (0x40039060), ADCSSMUX2 (0x40039080).

The bit-field values for these two registers are shown in Figure 7.13. The bit-field value and related function of this register is shown in Table 7.6.

It can be found from Table 7.6 and Figure 7.13 that both ADCSSMUX1 and ADCSSMUX2 registers only used lower 16 bits to provide 4 nibbles to select input channels for 4 samples.

The ADCSSMUX3 register is used for the SS3 sample sequencer. Since this sample sequencer can collect up to 1 sample, this register only uses the lower 4 bits to form 1 nibble to define input channels for this single sample.

![](img/29c1e26d256d271a32813b5132218e81_488_0.png)

Figure 7.13. The bit fields for the ADCSSMUX1, 2 registers. (Reprinted with the permission of the Texas Instruments Incorporated.)

### Table 7.6. Bit value and its function for ADCSSMUX1, 2 registers.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:16 | Reserved | 0x0 | Reserved |
| 15:12 | MUX3 | 0x0 | The 4th sample input channel select. This nibble is used to select the input channel number for the 4th sample. For example, 0x0 is for AIN0, 0x1 for AIN1, and so on. |
| 11:8 | MUX2 | 0x0 | The 3rd sample input channel select. This nibble is used to select the input channel number for the 3rd sample. |
| 7:4 | MUX1 | 0x0 | The 2nd sample input channel select. This nibble is used to select the input channel number for the 2nd sample. |
| 3:0 | MUX0 | 0x0 | The 1st sample input channel select. This nibble is used to select the input channel number for the 1st sample. |

The memory mapping addresses are: for ADC0, 0x400380A0; for ADC1, 0x400390A0.

The bit-field values for this register are shown in Figure 7.14. The bit-field value and related function of this register is shown in Table 7.7.

This register defines the analog input configuration for the sample executed with Sample Sequencer 3. This register is 4 bits wide and contains information for one possible sample.

### 7.5.3.2.2 ADC Sample Sequencer Control (ADCSSCTLn) Register

For all 4 sample sequencers, SS0–SS3, each sample sequencer has an ADCSSCTLn (n = 0–3) register. We need to discuss them one by one separately. First let’s take a look at the ADCSSCTL0 register that is working for the SS0 sample sequencer.

The memory mapping addresses are: for ADC0, 0x40038044; for ADC1, 0x40039044.

The bit-field values for this register are shown in Figure 7.15. The bit-field value and related function of the register ADCSSCTL0 is shown in Table 7.8.

![](img/29c1e26d256d271a32813b5132218e81_489_0.png)

Figure 7.14. The bit fields for the ADCSSMUX3 register. (Reprinted with the permission of the Texas Instruments Incorporated.)

### Table 7.7. Bit value and its function for ADCSSMUX3 register.

| Bit | Name | Reset | Function |
| :--- | :--- | :--- | :--- |
| 31:4 | Reserved | 0x0 | Reserved |
| 3:0 | MUX0 | 0x0 | The 1st sample input channel select. This nibble is used to select the input channel number for the 1st sample. For example, 0x0 is for AIN0, 0x1 for AIN1, and so on. |
