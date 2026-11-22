synchronously can unduly delay the servicing of other requests. PROACTOR, in contrast, is designed to maximize event-driven software performance. It implements a more *active* event demultiplexing and dispatching model in which services divide their processing into multiple self-contained parts and proactively initiate asynchronous execution of these parts. This design allows multiple services to execute concurrently, which can increase quality of service and throughput.

Consequently, REACTOR and PROACTOR are not really equally weighted alternatives, but rather are complementary patterns that trade-off programming simplicity and performance. Relatively simple event-driven software can benefit from a REACTOR-based design, whereas PROACTOR offers a more efficient and scalable event demultiplexing and dispatching model.

The following diagram illustrates how REACTOR and PROACTOR integrate into our pattern language.

![](bbox=[0.15, 0.42, 0.88, 0.86])