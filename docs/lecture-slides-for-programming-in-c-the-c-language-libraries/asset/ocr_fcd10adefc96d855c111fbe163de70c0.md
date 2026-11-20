+   - collects function call graph information and measures number of instructions executed and cache behavior for program
+   - does not measure execution time per se; but provides sufficient information to make clock cycle estimates (as is done in KCachegrind)
+   - can be used to determine cache hit/miss counts and miss rate on program wide, per function, and per source-code line basis
+   - simulates L1 instruction/data cache and L2 cache
+   - parameters for each cache can be specified (i.e., size, associativity, and line size) but default to values taken from machine's cache
+   - simplistic cache model only approximates real cache
+   - handles code in shared libraries
+   - typically 15 to 100 times slower (depending on whether cache and branch simulation enabled)
+   - does not fully support IEEE 754 (floating-point arithmetic standard)
+   - consequently, code that uses floating-point arithmetic in particular ways may not behave correctly