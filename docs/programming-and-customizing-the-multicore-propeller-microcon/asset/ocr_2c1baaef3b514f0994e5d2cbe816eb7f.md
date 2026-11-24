# # USING THE PROPELLER AS A VIRTUAL PERIPHERAL FOR MEDIA APPLICATIONS

André LaMothe

# ## Introduction

In this chapter, we are going to explore one of the most exciting uses of multicore processing; using the multicore processor as a *slave/server* to a host/client processor or computer. The multicore slave is issued commands via an *RPC* (remote procedure call) architecture, enabling the multicore processor (the Propeller chip, in our case) to execute commands on multiple processors with nearly zero load to the host/client issuing the commands. With this kind of architecture and a proper communications protocol(s), various virtual peripherals can be loaded into the multicore processor and executed on multiple cores, and the client/host can then communicate to these modules over a simple serial link and issue remote commands. Moreover, more advanced software could be developed that allows the host/client to request peripherals be loaded “on demand,” creating a truly robust system.

Based on the model developed in this chapter, you will be able to not only control the Propeller chip over a simple RS-232 serial link, but also create a platform that can be used for *SPI* (serial peripheral interface) or other high-speed “chip-to-chip” low-level wired links with little modification. With that in mind, here’s what’s in store:

+   - Introduction, setup, and demo
+   - System architecture
+   - Remote procedure call primer
+   - Virtual peripheral driver overview
+   - Client/host console development