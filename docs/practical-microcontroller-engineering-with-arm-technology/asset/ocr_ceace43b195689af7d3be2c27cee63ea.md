+   5. Optionally, you can use GPIO ADC Control (GPIOADCCTL) register to configure a GPIO pin as a source for the ADC trigger. By default, the processor is selected as the trigger source and the trigger is initiated by setting SSn bit in the ADCPSSI register (Section 7.5.3.3.3.2).

# ## 7.5.5.2 ADC Module Initialization

In order for the ADC module to be used as analog-to-digital converters, the PLL mode must be enabled and programmed to a supported crystal frequency in the RCC register (refer to Section 2.6.4.4 in Chapter 2 to get more details for this register). Using unsupported frequencies can cause faulty operation in the ADC module.

The initialization sequence for the ADC module is as follows:

+   1. Enable the ADC module clock by configuring the RCGCADC register to set bits R1 or R0 to 1 (see Section 7.5.3.3.1).

+   2. Optionally, you can configure the ADCCC register to select the different clock source for the ADC module. By default, the CS bits in the ADCCC register is 0x0 after a system reset, which means that either the 16-MHz system clock (if the PLL is bypassed) or the 16-MHz clock derived from PLL ÷ 25 is selected. The latter is a default setting after a system reset (refer to Section 7.5.3.3.1).

+   3. If required by the application, reconfigure the sample sequencer priorities in the ADCSSPRI register. The default configuration has Sample Sequencer 0 with the highest priority and Sample Sequencer 3 as the lowest priority.

Next let’s take a look at the sample sequencer initialization process.

# ## 7.5.5.3 Sample Sequencers Initialization

The initialization and configuration process for the sample sequencers are more complex than the module initialization because each sample sequencer has many different control parameters for each sample and each of them can be independently programmable.

The configuration process for each sample sequencer includes the following:

+   1. Before any sample sequencer can be configured or programmed, all sample sequencers must be disabled by clearing the corresponding ASENn bit in the ADCACTSS register (refer to Section 7.5.3.2.3). Programming of any sample sequencers is not allowed without having them enabled. Disabling the sequencer during programming prevents erroneous execution if a trigger event occurred during the configuration process.

+   2. Configure and select the trigger event for the sample sequencer in the ADCEMUX register (refer to Section 7.5.3.3.1).

+   3. When using a PWM generator as the trigger source, use the ADCTSSEL register to select from which PWM module the generator is located. The default setting selects the PWM module 0 for all generators.

+   4. For each sample in the sample sequencer, configure the corresponding input source in the ADCSSMUXn register (refer to Section 7.5.3.2.1).

+   5. For each sample in the sample sequencer, configure the sample control property in the corresponding nibble in the ADCSSCTLn register (refer to Section 7.5.3.2.2). When programming the last nibble, ensure that the END bit is set. Failure to set the END bit causes unpredictable behavior.