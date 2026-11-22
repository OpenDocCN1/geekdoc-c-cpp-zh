![](bbox=[0.105, 0.092, 0.745, 0.405])

**Figure 9.5.** An example of using Timer A to generate a PWM signal. (Reprinted with the permission of the Texas Instruments Incorporated.)

# ## 9.2.3.8 DMA Mode

Each timer has a µDMA channel and can provide a request signal to the µDMA controller. The request is a burst type and occurs whenever a timer raw interrupt condition occurs. The size of the µDMA transfer should be set to the amount of data that should be transferred whenever a timer event occurs.

For example, to transfer 256 items, 8 items at a time every 10 ms, configure a timer to generate a periodic timeout at 10 ms. Configure the µDMA transfer for a total of 256 items, with a burst size of 8 items. Each time when the timer times out, the µDMA controller transfers 8 items, until all 256 items have been transferred.

No other special steps are needed to enable Timers for µDMA operation.

# ## 9.2.9 Synchronizing GP Timer Blocks

The GPTM Synchronizing Control (GPTSYNC) register in the GPTM0 block can be used to synchronize selected timers to begin counting at the same time. Setting a bit in the GPTSYNC register causes the associated timer to perform the actions of a timeout event. No interrupt is generated when the timers are synchronized. If a timer is being used in concatenated mode, only the bit for Timer A should be set in the GPTSYNC register. All timers must use the same clock source for this feature to work correctly.

# ## 9.2.10 Concatenated Modes

The GPTM can be placed into concatenated mode by writing a 0x0 or a 0x1 to the GPTMCFG bit field in the GPTM Configuration (GPTMCFG) register. In both configurations, certain 16/32-bit GPTM registers are concatenated to form pseudo 32-bit registers.