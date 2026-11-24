# USES OF XOR FUNCTIONS

XOR gates are used in a number of different applications, both in software and in hardware. You can use an XOR gate as part of a one-bit adder that adds one bit to another bit (and provides a carry bit to string them together to make big adders), as well as stringing them together to build a pseudo-random number generator.

The coolest application we know of an XOR gate has to do with coding algorithms and the Reed-Solomon error-correction algorithm. Reed-Solomon algorithms kind of mix up your data by using XOR gates and then adding some additional data (redundant data — kind of a mashup of your data), and then you have a more robust data to transmit long distances (like from Pluto, our former ninth planet), which can have all sorts of events that cause noise in the data, corrupting bits and bytes.

When you receive the data, you use XOR gates again to reconstruct the original data, correcting any errors (up to a point) so you have good data. This allows us to transmit data much further with less power, because with the Reed-Solomon code you become error-tolerant.

Why do we know anything about this? Because John worked with a team on chips for Reed-Solomon codes in the 1980s at the University of Idaho for NASA. Our chips and derivatives ended up on projects like the Hubble Space Telescope and on John’s personal favorite, the New Horizons space probe, which visited Pluto and has recently visited Ultima Thule in the Oort Cloud. All the incredible pictures are going through all those little XOR gates.

# NumPy — NUMERICAL PYTHON

NumPy is a Python library designed to simplify writing code for matrix mathematics (a matrix is also known as a tensor) in linear algebra. NumPy also includes a number of higher mathematical functions that are useful in various types of AI. The start of the development of NumPy goes all the back to 1995 and one of the original Python matrix algebra packages.

It is now the preferred library and is also a part of SciPy and MatPlotLib, two common scientific packages for analysis and visualization of data.