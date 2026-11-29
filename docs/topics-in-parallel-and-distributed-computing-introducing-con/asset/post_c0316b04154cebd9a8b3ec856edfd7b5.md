
is that of metastability when an SR latch input changes simultaneously from SR = 11 to SR = 00. The output state depends on the gate delays in the paths to the outputs.) This illustration can generate situations in which the order of an execution (used in a distributed algorithm sense) can affect the outcome of an algorithm. Read/write hazards and cache consistency are examples [36].

### 5.6.2 FINITE STATE MACHINES

State diagrams of finite state machines can be used to reinforce the idea of a graph introduced in Section 5.2.1. In addition, finite state machine design examples can also convey PDC ideas. In this section we identify three such commonly used examples.

Bit serial adder: A bit-serial adder is a ripple-carry adder with only one full adder. An additional flip-flop conveys the carry-out of one bit position to the carry-in of the next bit position. This design, which uses few components, but which is slower and has synchronization requirements on the inputs and outputs, illustrates the cost performance trade-offs inherent in parallelism.

Bus arbiter: An arbiter selects one of a set of contenders according to some rule (which can be simple or as complex as the instructor wishes). When placed in the context of the earlier discussion of the bus, this illustrates the overhead inherent in sharing resources.

Pattern recognizer: A pattern recognizer accepts a stream of input symbols and outputs a 1 whenever the last k inputs coincide with a fixed reference string of length k. The reference string passes through the state diagram unimpeded from the initial state to the ACCEPT state. Any deviation from the reference string sets the progress back a little further away from the ACCEPT state. This is similar to a complex pipeline in which inputs move in tandem until something like a missed prediction causes the pipeline to start over.

### 5.6.3 VERILOG

Most modern offerings of digital logic courses also include an introduction to a hardware description language such as Verilog. Despite its similarity to C (in syntax and some semantics), Verilog code works very differently from (sequential) C code. This difference could be useful to illustrate the difference between sequential and parallel systems. Verilog code is inherently parallel. For example, two or more instantiations of a module in Verilog result in two or more pieces of hardware that have the potential to operate simultaneously. On the other hand, multiple calls to a C procedure run the procedure sequentially multiple times. Blocking and nonblocking assignments in Verilog also illustrate parallelism and (a)synchrony.

### 5.6.4 PROGRAMMABLE LOGIC DEVICES TO FIELD-PROGRAMMABLE GATE ARRAYS

Almost all digital logic texts cover programmable logic devices and some devote pages to more advanced devices such as complex programmable logic devices and field-programmable gate arrays. Field-programmable gate arrays, in particular, have assumed a mainstream presence in parallel computing as accelerators and in embedded systems. Some modern field-programmable gate arrays also have embedded processor cores. Depending on the depth of coverage in the digital logic course, field-programmable gate arrays could be used to inform students of the wide scope of digital logic in PDC, and perhaps to introduce concepts ranging from interconnect structures to the role of special-purpose accelerators and reconfigurable computing in general [22, 23].

### 5.6.5 PRACTICAL CONSIDERATIONS

Clock distribution and skew can reinforce ideas of scaling (seen in the context of fan-in, fan-out, adders, and counters). A clock distribution tree can also be used to revisit trees, interconnects, and broadcasting. The tree to depict binary numbers (Figure 5.1) can be extended to explain prefix codes.

## REFERENCES

- [1] L. Letunic, P. Bork, Interactive Tree Of Life (iTOL): an online tool for phylogenetic tree display and annotation, Bioinformatics 23 (2007) 127-128, doi: 10.1093/bioinformatics/btl529.
- [2] iTOL: Interactive Tree of Life, URL http://itol.embl.de/.
- [3] A. Espinoza-Valdez, R. Femat, F.C. Ordoz-Salazar, A model for renal arterial branching based on graph theory, Math. Biosci. 225 (2010) 36-43, doi:10.1016/j.mbs.2010.01.007.
- [4] W.J. Dally, B. Towles, Principles and Practices of Interconnection Networks, Morgan Kaufmann Publishers, San Francisco, CA, USA, 2004, ISBN 0122007514, 978-0122007514.
- [5] J. Duato, S. Yalamanchili, L. Ni, Interconnection Networks, Morgan Kaufmann Publishers, San Francisco, CA, USA, 2003, ISBN 1558608524, 978-1558608528.
- [6] F.T. Leighton, Introduction to Parallel Algorithms and Architectures: Arrays, Trees, Hypercubes, Morgan Kaufmann Publishers, San Mateo, CA, USA, 1992, ISBN 1558601171, 978-1558601178.
- [7] M. Brazill, R. Graham, D. Thomas, M. Zachariasen, On the history of the Euclidean Steiner tree problem, Arch. Hist. Exact Sci. 68 (3) (2014) 327-354, ISSN 0003-9519, doi:10.1007/s00407-013-0127-z.
- [8] C.E. Leiserson, Fat-trees: universal networks for hardware-efficient supercomputing, IEEE Trans. Comput. C-34 (1985) 892-901, doi:10.1109/TC.1985.6312192.
- [9] T.H. Cormen, C.E. Leiserson, R.L. Rivest, C. Stein, Introduction to Algorithms, MIT Press, Cambridge, MA, USA, 2009, ISBN 0262033844, 978-0262033848.
- [10] IPv4 AS Core: Visualizing IPv4 and IPv6 Internet Topology at a Macroscopic Scale in 2013, URL http://www.caida.org/research/topology/as_core_network/.
- [11] L. Stockmeyer, U. Vishkin, Simulation of parallel random access machines by circuits, SIAM J. Comput. 13 (1984) 409-422, doi:10.1137/0213027.
- [12] PCI-SIG Specifications, URL http://www.pcisig.com/specifications/.
- [13] IEEE Standard 802.3-2012: Ethernet, URL http://standards.ieee.org/findstds/standard/802.3-2012.html.
- [14] IEEE Standard 1394-2008: High Performance Serial Bus, URL http://standards.ieee.org/findstds/standard/1394-2008.html.
- [15] Universal Serial Bus (USB). URL http://www.usb.org/home.
- [16] Y.-K. Kwok, I. Ahmad, Static scheduling algorithms for allocating directed task graphs to multiprocessors, ACM Comput. Surv. 31 (1999) 406-471. doi:10.1145/344588.344618.
- [17] S. Pande, D.P. Agrawal, Compiler Optimizations for Scalable Parallel Systems: Languages, Compilation Techniques, and Run Time Systems, Springer-Verlag, Berlin, Germany, 2001. ISBN 3540419454, 978-3540419457.
- [18] M. Herlihy, N. Shavit, The Art of Multiprocessor Programming, Morgan Kaufmann Publishers, Waltham, MA, USA, 2013. ISBN 0123973376, 978-0123973375.
- [19] N.R. Adiga, M.A. Blumrich, D. Chen, P. Coteus, A.Gara, M.E. Giampapa, P. Heidelberger, S. Singh, B. Steinmacher-Burow, T. Takken, M. Tsao, P. Vranas, Blue Gene/L Torus Interconnection Network, IBM J. Res. Dev. 49 (2005) 265-276.
- [20] The Cray XT5 System Highlights, URL http://cray.com/Assets/PDFs/products/xt/CrayXTSBrochure.pdf.
- [21] Y. Akima, Y. Takagi, T. Inoue, S. Hiramoto, T. Shimizu, The Tofu Interconnect, in: Proceedings of 19th IEEE Symposium on High Performance Interconnects, 2011, pp. 87-94.
- [22] S. Hauck, A. DeHon, Reconfigurable Computing: The Theory and Practice of FPGA-Based Computation, Morgan Kaufmann Publishers, Burlington, MA, USA, 2008. ISBN 0123705223, 978-0123705228.
- [23] R. Vaidyanathan, J.L. Trahan, Dynamic Reconfiguration: Architectures and Algorithms, Kluwer Academic Publishers, New York, NY, USA, 2004. ISBN 0306481898, 978-0306481895.
- [24] H. Atiya, J. Welch, Distributed Computing: Fundamentals, Simulations and Advanced Topics (2nd edition), John Wiley Interscience, Hoboken, NJ, USA, 2004. ISBN 0-471-453242.
- [25] N.A. Lynch, Distributed Algorithms, Morgan Kaufmann Publishers Inc., San Francisco, CA, USA, 1996. ISBN 1558603844.
- [26] M.D. Hill, M.R. Marty, Amdahl's law in the multicore era, IEEE Comput. 41 (2008) 33-38. doi:10.1109/MC.2008.87.
- [27] R. Subramaniam, Y.N. Patt, E. Sprangle, A. Rohillah, A. Ghuloum, D. Carmean, Asymmetric Chip Multiprocessors: Balancing Hardware Efficiency and Programmer Efficiency (TR-HPS-2007-001), 2007. URL http://hpcc.ece.utexas.edu/pub/TR-HPS-2007-001.pdf.
- [28] S. Aluru, N. Futamura, K. Mehrotra, Parallel biological sequence comparison using prefix computations, J. Parallel Distrib. Comput. 63 (2003) 264-272. doi:10.1016/S0743-7315(03)00010-8.
- [29] G.E. Blelloch, Prefix sums and their applications, in: J.H. Reif (Ed.), Synthesis of Parallel Algorithms, Morgan Kaufmann Publishers, San Francisco, CA, USA, ISBN 155860135X, 978-1558601352, 1993, pp. 35-60.
- [30] H.P. Dharmasena, R. Vaidyanathan, The mesh with binary tree networks: an enhanced mesh with low bus-loading, J. Interconnect. Netw. 05 (2004) 131-150. doi:10.1142/S0219265904001064.
- [31] J.Jajá, An Introduction to Parallel Algorithms, Addison Wesley Publishing Co., Reading, MA, USA, 1992. ISBN 0201548569, 978-0201548563.
- [32] P.M. Kogge, H.S. Stone, A parallel algorithm for the efficient solution of a general class of recurrence equations, IEEE Trans. Comput. C-22 (1973) 786-793. doi:10.1109/TC.1973.5009159.
