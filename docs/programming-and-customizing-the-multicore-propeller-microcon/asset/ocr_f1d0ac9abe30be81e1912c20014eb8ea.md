Try different size capacitors. The RC Time object has a TimeOut method that defaults to 10 ms (clkfreq/100). For larger capacitors, it may be necessary to call the RC Time object's TimeOut method and pass it a larger timeout value, such as 100 ms, which is clkfreq/10.

# OTHER RC DECAY AND GROWTH CIRCUIT VARIETIES

Photodiodes generate current flow in proportion to light intensity, and devices such as the AD592 temperature probe allow current to pass proportional to temperature. Phototransistors also allow current through based on light intensity, but the relationship between current and light is not necessarily linear. In all these cases, instead of allowing the capacitor to discharge through the element, these devices conduct current either into or out of the capacitor. Depending on the current direction, voltage across the capacitor will either increase or decrease, and the resulting growth or decay measurement can be used to quantify the current and the physical property it represents.

> Information: For more information on the AD592 temperature probe and blue-enhanced photodiode featured in this section, see the Applied Sensors Kit and PDF documentation available from www.parallax.com. This is also a good source of information for fluid level and salinity sensing with RC decay.

The AD592 temperature probe shown in Fig. 4-18 is designed to measure the temperature of liquids. For this circuit, the I/O pin has to apply a low signal to discharge the capacitor. When the I/O pin direction is changed to input, the AD592 allows current to pass in proportion to temperature, and the voltage at the upper capacitor plate increases.

![](bbox=[0.06, 0.57, 0.93, 0.9])

Figure 4-18 AD592 temperature probe.