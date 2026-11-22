(9) The number of bits that are operated on in parallel by the unit is indicated by a subscript, e.g.

+   - I₁₆ a 16-bit instruction unit,
+   - E₆₄ a 64-bit execution unit.

Multiple instruction streams processed by a single I-unit, as in the Denelcor HEP, can be indicated by a multiplier showing the possible number of streams, e.g.

+   - IP₂₀,₆₄ the instruction processing unit within a PEM of the Denelcor HEP, which processes 50 64-bit user instruction streams in a pipelined fashion.

If the multiplier is omitted, one stream is implied. The following notation is used for memory units. Note that each section of memory that operates independently (i.e. each memory bank) is treated as a separate memory unit. An asterisk is used for "times" or multiply, e.g.

+   - ⁿM_{w*b} a one-dimensional memory divided into n banks; each bank contains w words of b bits and when accessed delivers b bits in parallel,
+   - M_{1K*32} a one-dimensional memory circuit with 1024 32-bit words,
+   - 8M_{64,64} the eight vector registers of the CRAY-1, each holding 64 64-bit numbers,
+   - O_{w*b} a two-dimensional orthogonal memory of w words of b bits, that delivers either a word slice of b bits or a bit slice of w bits.

(10) The characteristic time associated with the operation of a unit is indicated by a superscript. The unit of measurement is nanoseconds unless otherwise stated in supporting text or as a comment in parentheses; e.g.

+   - I⁴⁰ instruction unit with clock period of 40 ns,
+   - E²⁰⁰ execution unit with average operation time of 200 ns,
+   - M⁶⁵⁰ memory unit with access time of 650 ns.

# B Connections between units

(11) Databus connections between two units are indicated by the following connectors:

+   - - a connection of unspecified type,
+   - <- a simplex connection to the left,
+   - -> a simplex connection to the right,
+   - <-> a full duplex connection,
+   - <-/-> a half duplex connection.