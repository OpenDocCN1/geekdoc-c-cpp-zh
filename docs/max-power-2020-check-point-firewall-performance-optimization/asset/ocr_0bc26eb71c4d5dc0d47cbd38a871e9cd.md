attempt if a ring buffer slot has opened up, the frame is successfully transferred and no frame loss occurs. So essentially the NIC is using its own onboard hardware buffer as an extension of the ring buffer, and trying its best to keep frames from getting discarded and RX-DRP getting incremented.

However what happens if the ring buffer for an interface is almost constantly full, because the Gaia SoftIRQ processing cannot keep up with the onslaught of frames arriving at the NIC? Eventually the NIC hardware buffer starts to fill up with frames that cannot be transferred to the Gaia ring buffer quickly enough. As the NIC hardware buffer nears its capacity, if Ethernet Flow Control (covered in Chapter 2) is enabled the NIC will send a “pause” frame to the switch telling it to stop sending for a moment, so it can try to catch up and not overrun its own hardware buffer. Unfortunately Ethernet Flow Control is disabled on most switches my default, so most of the time the switch will ignore the pause frame and keep sending anyway.

Eventually the inevitable happens: a frame arrives at the NIC, the Gaia ring buffer is full, and the NIC hardware buffer is completely full as well. There is nowhere for the incoming frame to go, so it is discarded and the NIC driver increments both RX-DRP and RX-OVR together to indicate the “backpressure” that resulted in a frame being lost.

The remediation strategies for this issue are covered in the next section, and are the same regardless of whether RX-DRP is incrementing independently of other network error counters on your firewall, or in “lockstep” with RX-OVR as described above.

# Remediating Network Buffering Misses (RX-DRP)

There are three methods to lower the RX-DRP rate if buffering misses are occurring:

+   1) The best way: Allocate additional core processing resources for handling SoftIRQs in a more timely fashion, which automatically leverages Multi-Queue to spread the SoftIRQ load across multiple SND/IRQ cores.

+   2) Not desirable but unavoidable in some cases: Increase the size of the RX ring buffer for more interface buffering capability.