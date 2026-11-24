than print terminal text, play some sound, read keyboards, and so on. No real work can be accomplished with standard serial. Hence, we need to take it to the next level and explore some of the more advanced serial communications protocols that are faster than RS-232. Two schemes come to mind immediately: SPI (serial peripheral interface) and I²C (inter-integrated circuit). Both of these protocols are electrical and packet-based, and support speeds in the MHz range (25 MHz roughly is common for SPI). Therefore, with either of these protocols, we can increase our command bandwidth for RPC calls by a factor of nearly 10- to 100-fold!

Before we talk about how we might use these protocols and rewrite the current serial code, let's take a few moments and review a crash course on both protocols for those readers who aren't familiar with the technical specifications of each protocol.

# SPI BUS BASICS

SPI was originally developed by Motorola. It's one of two popular modern serial standards, including I²C by Phillips. SPI—unlike I²C, which has no separate clock—is a clocked synchronous serial protocol that supports full-duplex communication. However, I²C only takes two wires and a ground, whereas SPI needs three wires, a ground, and potentially chip-select lines to enable the slave devices. But SPI is much faster, so in many cases, speed wins and the extra clock line is warranted. The advantage of I²C is that you can potentially hook hundreds of I²C devices on the same two-bus lines since I²C devices have addresses that they respond to. The SPI bus protocol, on the other hand, requires that every SPI slave has its own chip-select line.

Figure 10-13 shows a simple diagram between a master (left) and a slave (right) SPI device and the signals between them, which are:

+   - SCLK Serial Clock (output from master)
+   - MOSI/SIMO Master Output, Slave Input (output from master)
+   - MISO/SOMI Master Input, Slave Output (output from slave)
+   - SS Slave Select (active low; output from master)

SPI is fast, since not only is it clocked, but it's also a simultaneous full-duplex protocol, which means that as you clock data out of the master into the slave, data is clocked from the slave into the master. This is facilitated by a transmit-and-receive bit buffer that constantly recirculates, as shown in Fig. 10-14.

![](bbox=[0.156, 0.802, 0.714, 0.898])

Figure 10-13 The SPI electrical interface.