As mentioned earlier, condenser microphones (including the electret mic) convert fluctuations in air pressure to fluctuations in voltage. The Sigma-Delta ADC does a great job of measuring these voltages, and the ViewPort software introduced in the previous chapter can also do a great job of graphically displaying the time-varying voltage signal. The Propeller chip measures with the Sigma-Delta ADC. Figure 4-34 shows the mic’s output in response to a whistle in ViewPort’s analog view. The Oscilloscope pane displays the ADC measurements versus time, and the Spectrum Analyzer pane displays signal strength versus frequency. The cursor on the Spectrum Analyzer pane can be positioned with the mouse cursor at the top of the spike in the graph to determine that the tone is 1.24 kHz at a glance.

Although the whistle is a single frequency, which could also be measured by dividing the period of the sine wave into 1, the Spectrum Analyzer pane is exceedingly useful for displaying the component sine waves and magnitudes in signals such as spoken

![](bbox=[0.08, 0.38, 0.92, 0.89])

# Figure 4-34 ViewPort analog view.