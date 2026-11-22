of samples, 8 samples, but the SS3 has the smallest number of samples, only 1 sample, can be collected and stored in that sequencer.

Before each sample sequencer can be implemented to capture any sample data, it must be configured first to define the way and the function for each sample to be collected since each sample in a sample sequencer can be individually programmed to determine:

+   1. From which input channel or GPIO pin is this sample should be collected?
+   2. Is this sample collected from a GPIO pin or from the ADC temperature sensor?
+   3. Can this sample trigger an interrupt when it is collected?
+   4. Is this sample the last sample in this sequence?
+   5. Is this sample collected in single-end mode or differential-input mode?
+   6. How and when should we enable and disable a sample sequencer?
+   7. How do we check the ADC working status? Is it busy or idle?
+   8. How do we initiate a sample sequencer to begin to work if all configurations are done?
+   9. How and from where do we get the conversion results when an ADC job is done?

In order to answer these questions, we need to have a closer look at related control registers in the Sample Sequencern block and Control/Status block shown in Figure 7.8 since each sample sequencer is controlled and managed by these registers in those blocks.

In the following sections we will discuss these registers one by one based on the order of the questions listed above. Since the bit fields are different for each sample sequencer, we will discuss them separately.

# 7.5.3.2.1 ADC Sample Sequencer Input Multiplexer Select (ADCSSMUXn) Register

For all four sample sequencers, SS0~SS3, each sample sequencer has an ADCSSMUXn (n = 0~3) register. We need to discuss them one by one separately. First let’s take a look at an ADCSSMUX0 register that is working for an SS0 sample sequencer.

The memory mapping addresses are: for ADC0, 0x40038040; for ADC1, 0x40039040.

The bit-field values for this register are shown in Figure 7.12. The bit-field value and related function of this register is shown in Table 7.5.

This register defines the analog input pin configuration for each sample in a sequence executed with Sample Sequencer 0. This register is 32 bits wide and contains information for 8 possible samples.

Since 8 samples can be collected by this SS0, this 32-bit register is divided into 8 nibbles and each nibble contains 4 bits, MUXn, and it can be used to define an analog input channel from which the sample can be collected.

![](bbox=[0.19, 0.78, 0.9, 0.9])

Figure 7.12. The bit fields for the ADCSSMUX0 register. (Reprinted with the permission of the Texas Instruments Incorporated.)