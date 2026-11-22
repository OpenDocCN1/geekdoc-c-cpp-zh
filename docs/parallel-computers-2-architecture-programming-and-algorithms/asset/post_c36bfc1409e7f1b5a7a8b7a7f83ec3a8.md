
![](img/e827a1dffa5276576313dc41ef4c7c70_131_0.png)

FIGURE 1.23 Absolute performance of the FET6 program on one to ten FPS 164s. Note that the performance reaches a peak of \(\bar{R}\) for \(\bar{p}\) processors. The measured values are fitted to equation (1.31a) with \(R_{\infty} = 0.5\), \(p_{1/2} = 5.5\), \(\bar{R} = 0.25\), \(\bar{p} = 7.1\) and \(n = 5\). If the overhead of synchronisation could be eliminated the performance would follow the broken curve which asymptotes at \(R_{\infty}\).

\(R_{\infty} = 0.5\) time-steps per second \((S_{\infty} = 6.2)\) \(p_{1/2} = 5.5 \quad \bar{p} = 7.1 \quad n = 5.\) (1.32)

The maximum value of the performance is then, from equation (1.31b),

\(\bar{R} = 0.25\) time-steps per second \((\mathfrak{S} = 3.1).\) (1.33)

We can interpret the significance of these parameters as follows. The value of \(\bar{p} = 7.1\) means that the parallelised program cannot usefully utilise more than seven processors, and in this sense is reasonably well matched to the ten-processor /CAP system. Values of \((\bar{R}, \bar{p})\) depend on the synchronisation overhead. If it were possible to reduce this substantially by additional synchronisation hardware or improvements to the software, the effect would be represented by increasing \(\bar{p} \to \infty\) and \(\bar{R} \to R_{\infty}\). Since synchronisation takes place on the host, this could be achieved by providing a faster host computer on the /CAP system. The parameter \(R_{\infty}\) is thus the maximum possible performance for the program when synchronisation time is negligible. Ninety per cent of this performance can be achieved if the number of processors \(p = 9p_{1/2} = 50\), which indicates that this particular program would benefit from the use of more processors than the ten that are available on the Rome /CAP system, provided the synchronisation overheads are substantially reduced.

In figure 1.23 ideally the performance would follow the ideal line \(pR_1\), along which the performance is \(p\) times that for a single processor (this is the ideal of so-called linear speed-up). However, because only part of the program is parallelised, Amdahl's law limits the performance to less than \( R_{\infty} = 0.5 \) time-step/s. Thus the Amdahl wall in this plot is an Amdahl ceiling.

In the absence of synchronisation overheads the performance would follow the pipeline function with \( p_{1/2} = 5.5 \) processors, and this is shown as the broken curve. However, after about five processors, synchronisation overheads rapidly reduce the performance, which is seen to peak at \( \bar{p} = 7.1 \) processors when the performance is \( \bar{R} = 0.25 \), a speed-up of only \( \mathfrak{S} = 3.1 \) compared with the performance on a single processor is found.

This behaviour of program performance as a function of number of processors is typical of MIMD computer systems. One's concern is to produce hardware and software that make \( R_{\infty} \) and \( \bar{p} \) as large as possible, and \( p_{1/2} \) as small as possible.

## 2 Pipelined Computers

### 2.1 SELECTION AND COMPARISON

In this chapter we describe in detail the architecture, technology and performance of several pipelined computers. First we discuss the latest models of the CRAY series of supercomputers, that is to say the CRAY X-MP and CRAY-2. These have been by far the most commercially successful, and some 88 of the original CRAY-1 computers, and its successors the CRAY-1S, -1M and X-MP had been installed by 1985. Three prototype one-cpu CRAY-2 computers were installed in test sites in 1984/5 and a total of 13 full 4-cpu systems had been installed by the end of 1987.

The second computer series described, the CDC CYBER 205, is now also well established with sales in the region of 30 by 1985. Its architecture has a long history going back to the CDC STAR 100 which was conceived in the mid-1960s, and is sufficiently different from that of the CRAY series to make a separate study worthwhile. The future of this line lies with the ETA10, which can be described as eight CYBER 205 CPUs attached to a common memory, and implemented in cMOS technology cooled by liquid nitrogen. With this interesting development one can be assured that the CYBER 205 architecture will also be of lasting interest.

The three Japanese vector computers, the FUJITSU VP 100/200, HITACHI S-810/10 and 20, and the NEC SX1/SX2, appeared later and clearly owe much to the CRAY and CYBER 205 architectures. These are so similar that we treat them together in a comparative fashion.

The last series of pipelined architectures that we discuss is the Floating Point Systems 164 and 164/MAX. These computers have almost the same architecture as that of the earlier FPS-120B and FPS-100, and over 5500 of this series of computers had been installed by 1985. They have the advantage of being within the price range of a wide range of industries and universities, and when properly programmed can give exceptional price performance. Of particular interest is the availability of matrix accelerator, or MAX, boards, up to 15 of which can be attached to an FPS-164. Each of these is equivalent to two additional FPS-164 cpus under single-instruction control. For the right matrix problems, performance in the supercomputer range can be obtained at minicomputer cost. A further interesting development is that by Clementi at IBM Kingston and Rome, and Wilson at Cornell University, which combines about ten FPS-164s to a host computer, making an economic MIMD system for the solution of large scientific problems. For these reasons, the FPS-164 architecture is also certain to be of lasting significance.

In the comparisons below we will describe: the physical layout, in order to give an idea of the size and appearance of the machine; the overall architecture, in order to appreciate the main storage areas, data paths, transfer rates and computing elements; the technology, in order to be aware of, for example, the level of integration; the instruction set, in order to give an idea of its richness; the software, in order to gauge the amount available and its breadth; and then finally the performance is judged by measurements of $r_{\infty}$ and $n_{1/2}$ obtained where possible by running programs on the computers.

### 2.2 THE CRAY X-MP AND CRAY-2

The CRAY X-MP and CRAY-2 are both manufactured by Cray Research Inc. in Chippewa Falls, Wisconsin, USA. They are derivatives of the CRAY-1 computer which was designed by Seymour Cray and first installed at the Los Alamos Scientific Laboratory in 1976 (Auerbach 1976b, Hockney 1977, Russell 1978, Dungworth 1979, Hockney and Jesshope 1981). The development of the CRAY X-MP, which is a multiprocessor version of the CRAY-1, is due to Steve Chen and his team (Chen 1984) in Chippewa Falls. A two-cpu version was announced in 1982, and a four-cpu version in 1984. Data on the CRAY X-MP is taken primarily from the CRAY X-MP Computer Systems reference manuals (Cray 1982, 1984a, 1984b). The next development in this series is the CRAY Y-MP, which was announced in 1987. This is anticipated to have a clock period of 4–5 ns, and to comprise of up to 16 cpus and have 32 Mword of common memory, backed up with a secondary memory of 1 Gword.

The CRAY-2, on the other hand, has been developed as a separate project by Seymour Cray at his Chippewa Falls laboratory. It uses more advanced circuit technology and a new concept in cooling. This permits the use of the fastest clock currently, circa 1988, found in production computers with a period of 4.1 ns. The CRAY-2 was announced as a product in 1985 (Cray 1985).

#### 2.2.1 Physical layout

The most striking feature of all CRAY computers is their small size. This is well illustrated in figure 2.1 which shows a typical CRAY X-MP installation. At the centre is the CRAY X-MP itself which is housed in the same three-quarter cylindrical mounting that has been a characteristic of the earlier CRAY-1 and CRAY-1S computers. To the left is a quarter-cylinder housing the solid state device (ssd) which is sometimes referred to as a solid state disc, and to the right is another quarter-cylinder housing the I/O subsystem (ios).

The CRAY X-MP comprises a central 4 1/2 ft diameter cylindrical column 6 1/2 ft high, surrounded by a circular seat bringing the diameter at floor level to about 9 ft. The central column is divided into three 90° segments each of

![](img/e827a1dffa5276576313dc41ef4c7c70_135_0.png)

FIGURE 2.1 A typical CRAY X-MP installation, showing the computer in the centre, the I/O subsystem on the right and the solid state device (ssd) on the left. (Photograph courtesy of Cray Research Inc.)
