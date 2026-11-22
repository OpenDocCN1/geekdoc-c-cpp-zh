# Pipes and Filters **

When transforming a Domain MODEL (182) into a technical software architecture ...
... we must sometimes provide a design that is suitable for processing data streams.

♦♦♦

Some applications process streams of data: input data streams are transformed stepwise into output data streams. However, using common and familiar request/response semantics for structuring such types of application is typically impractical. Instead we must specify an appropriate data flow model for them.

Modeling a data-flow-driven application raises some non-trivial developmental and operational challenges. First, the parts of the application should correspond to discrete and distinguishable actions on the data flow. Second, some usage scenarios require explicit access to intermediate yet meaningful results. Third, the chosen data flow model should allow applications to read, process, and write data streams incrementally rather than wholesale and sequentially so that throughput is maximized. Last but not least, long-duration processing activities must not become a performance bottleneck.

Therefore:

**Divide the application's task into several self-contained data processing steps and connect these steps to a data processing pipeline via intermediate data buffers.**

![](bbox=[0.145, 0.695, 0.825, 0.815])

Implement each processing step as a separate filter component that consumes and delivers data incrementally, and chain the filters such