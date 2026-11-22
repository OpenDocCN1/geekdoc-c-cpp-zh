In advance literature for the floating-point transputer, INMOS claims that the 20 MHz part would execute at a sustained rate in excess of 1.5 Mflop/s. This would make it a very powerful chip. These claims have been verified on engineering samples tested at Southampton University. If the application allows, the transputer could be used with very little support circuitry and one could, for example, imagine of the order of 32 transputer chips on a single IBM format circuit board, using no external memory. This board would add an astonishing 50 Mflop/s to a personal computer system. Table 3.13 gives operation times for IEEE floating-point on the T800, as taken from INMOS' advanced literature.

# (v) Building systems with transputers

Transputers can be used in a variety of applications and in a variety of ways, and there are now many transputer-based systems on the market, including racks of transputer development cards from INMOS. However, it does not matter whether code or data may be partitioned over the transputer network (see §4.5); it is the communications issues which determine the mapping of code and the configuration of links.

Communications play an important role in all well designed systems. The communications bottleneck in a conventional processor is typically the processor-to-memory interface, which is usually the off-chip interface. Communications, not surprisingly, can also limit the performance of parallel machines, although here the limit arises in processor-to-processor communications. Moreover, this problem is fundamental, and although it can be moved

TABLE 3.13 Floating-point operation times for the T800 transputer. The -20 is a 20 MHz part and the -30 a 30 MHz part. All times in ns.

| Operation | T800-30 Single | T800-30 Double | T800-20 Single | T800-20 Double |
|---|---|---|---|---|
| Addition | 233 | 233 | 350 | 350 |
| Subtraction | 233 | 233 | 350 | 350 |
| Multiplication | 433 | 700 | 650 | 1050 |
| Division | 633 | 1133 | 950 | 1700 |