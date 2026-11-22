implementation. That is, it provides all the advantages of information hiding (Section 7.6) without having to actually hide the implementation details.

# 8.6.3 Bridge Design Pattern

The aim of the bridge design pattern is to decouple an abstraction from its implementation so that the two can be changed independently of one another. The bridge pattern is sometimes called a driver (for example, a printer driver or video driver).

Suppose that part of a design is hardware-dependent, but the rest is not. The design then consists of two pieces. Those parts of the design that are hardware-dependent are put on one side of the bridge, the hardware-independent pieces on the other side. In this way, the abstract operations are uncoupled from the hardware-dependent parts; there is a “bridge” between the two parts. Now, if the hardware changes, the modifications to the design and the code are localized to only one side of the bridge. The bridge design pattern can therefore be viewed as a way of achieving information hiding via encapsulation.

This is shown in Figure 8.7. The implementation-independent piece is in classes Abstract Conceptualization and Refined Conceptualization, and the implementation-dependent piece is in classes Abstract Implementation and Concrete Implementation.

# FIGURE 8.7 The bridge design pattern.

![](bbox=[0.05, 0.565, 0.95, 0.915])