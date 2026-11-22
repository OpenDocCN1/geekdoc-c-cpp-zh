In nMOS circuits, because transistor T2 does not switch but only acts as a passive resistor, there is an asymmetry in the rise and fall times associated with this technology. The pull-down is active and typically requires 1–5 ns, whereas the pull-up is passive and requires 4–20 ns. This is shown in figure 6.5(a), which shows transient voltage and current characteristics. (Note: gate delay in nMOS technologies is very sensitive to gate loading; these figures represent well-loaded gates.)

CMOS technology avoids the long pull-up delay by using active pull-up and pull-down. As pMOS has opposite polarity to nMOS, they can be used in a complementary pair to form the basic inverter gate (see figure 6.4(a)). This forms an almost symmetrical inverter (there are differences in carrier mobility) in which only one gate is ever turned on. The NAND and NOR gates are constructed using two complementary pairs of transistors. The NAND gate, shown in figure 6.4(b), uses the p-type transistors in parallel and n-type

![](bbox=[0.28, 0.41, 0.6, 0.62])

![](bbox=[0.28, 0.64, 0.75, 0.85])

FIGURE 6.4 Complementary MOS (CMOS) logic circuits: (a) basic inverter; (b) NAND gate.