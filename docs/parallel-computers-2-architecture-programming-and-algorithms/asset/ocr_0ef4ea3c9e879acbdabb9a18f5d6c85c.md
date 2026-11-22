including those on irregular data structures. For example, other topologies, such as trees and graphs, may be efficiently implemented, although not with the dynamic flexibility of using a packet-based communications system. However, the mechanisms can also be exploited to provide reasonably efficient software implementations of packet routing over the RPA, as will be shown later.

The RPA approach to virtual structure parallelism allows a single code to be executed on different physical realisations of replicated systems, without any recoding; moreover, this is true at the low level, as microcode routines can adapt to different configurations of array size and structure by parametrisation.

# (ii) The RPA implementation

The RPA array is constructed from a very flexible processing element in a two-dimensional, four-connected lattice, with wrap-around at both edges. A single RPA system is illustrated in figure 3.58. The array of RPA pes has

![](bbox=[0.29, 0.415, 0.72, 0.78])

FIGURE 3.58 The RPA computer system, showing the array, the controller and host, with the interaction between the three components.