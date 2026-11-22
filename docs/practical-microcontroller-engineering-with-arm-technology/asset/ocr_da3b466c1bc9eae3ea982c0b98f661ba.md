# 9.2.2.1 Prescaler Registers

Depending on different operational modes, this prescaler has different functions.

+   • When working on count down in one-shot or periodic modes, this prescaler works as a true prescaler and the whole start value is divided into two parts: the real start value is loaded into the GPTMnTnILR register and the prescaler is loaded into the GPTMTnPR register. The prescaler value works as a divider to divide the input clock frequency to certain value, and therefore to get a desired working cycle T0, and this T0 can be used by the counter as a timing-cycle-base to do the counting down jobs. The timer period obtained by the countdown is: (start value) × (prescale + 1) × T0.

+   • When working on count up in one-shot or periodic modes, the prescaler works as a timer extension and holds the MSB of the counter. When timer gets its upper bound stored in the GPTMTnILR register, the MSB in the GPTMTnPR register is reduced by 1, and the timer continues to count up until a 0 is obtained from the GPTMTnPR register.

# 9.2.2.2 Match Registers

The GPTM Timer A Match (GPTMTAMATCHR) register can be used to load a match value, and this value can be compared with the current timer value stored in the GPTM Timer A (GPTMTAR) register to trigger a matching interrupt or set a flag to indicate that a time value matching has occurred if both values are equal. The GPTM Timer B has the similar registers and functions.

# 9.2.2.3 Shadow Registers

The so-called shadow registers are exactly the GPTM Timer A Value (GPTMTAV) register and GPTM Timer B Value (GPTMTBV) register.

In a 16-bit mode, bits 15:0 of the GPTMTAV register contain the value of the current counter and bits 23:16 contain the current, free-running value of the prescaler, which is the upper 8 bits of the count in the Input Count Edge, Input Edge Time, PWM, and one-shot or periodic count-up modes. In one-shot or periodic count-down modes, the prescaler stored in 23:16 is a true prescaler, meaning that bits 23:16 count down before decrementing the value in bits 15:0.

However, the GPTM Timer A Prescale (GPTMTAPR) register is used to store the prescaler value for the Timer A module; therefore the GPTMTAV can be considered as a shadow of the GPTMTAPR register. In fact, bits 23:16 in the GPTMTAV register contain a duplicated value of the prescaler stored in the GPTMTAPR register.

# 9.2.3 The General-Purpose Timer Module Operational Modes

Each GPTM block can work in one of the following modes:

+   1. One-Shot Timer Mode.
+   2. Periodic Timer Mode.
+   3. Periodic Snapshot Timer Mode.
+   4. Wait-for-Trigger Mode.
+   5. Real-Time Clock Timer Mode.