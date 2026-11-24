![](bbox=[0.14, 0.1, 0.56, 0.29])

# Figure 4-32 Sigma-Delta component values.

in turn reduces the number of components and system complexity. If the ratio of input to feedback resistors is reversed, it results in attenuated A/D measurements, which allows the ADC to work with larger voltage input ranges if needed.

# Test Sigma-Delta AC Signal Measurements

Figure 4-33 shows a Sigma-Delta microphone monitoring circuit built into the Propeller Demo Board. The 0.1 µF capacitor in the figure is called a coupling capacitor, and it allows the mic's AC signals to pass through stripped of any DC component. Regardless of the DC offset the microphone signals were riding to the left of the coupling capacitor, the voltage fluctuations (AC signals) transfer to the 1.65 V offset that the counter module maintains on the right side of the coupling capacitor.

> Tip: This circuit can also be built with the Propeller Education Kit and a condenser mic (available at hobby electronics stores). For the PE Kit, make sure to use the 100 pF capacitors marked 101 that come with the kit instead of the 1 nF capacitors the Propeller Demo Board uses.

![](bbox=[0.14, 0.66, 0.56, 0.88])

# Figure 4-33 AC Sigma-Delta circuit connected to a microphone.