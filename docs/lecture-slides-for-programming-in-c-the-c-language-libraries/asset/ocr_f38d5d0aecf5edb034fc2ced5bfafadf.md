+   - hardware performance counters are specialized registers used to measure various aspects of processor performance

+   - hardware counters can provide insight into:

+     - timing

+     - cache behaviors (e.g., cache misses and cache coherence protocol events)

+     - branch behaviors (e.g., incorrect branch predictions)

+     - pipeline behavior (e.g., stalls)

+     - memory and resource access patterns

+     - floating-point efficiency

+     - instructions per cycle

+   - hardware counter information can be obtained with:

+     - subroutine or basic block resolution

+     - process or thread attribution

+   - provide low-level information that often cannot be obtained easily through other means

+   - useful for performance analysis and tuning (e.g., identifying bottlenecks in code)

+   - use of hardware performance counters has no or little overhead