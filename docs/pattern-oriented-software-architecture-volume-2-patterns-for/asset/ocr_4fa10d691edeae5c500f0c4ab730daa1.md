![](bbox=[0.05, 0.05, 0.95, 0.5])

# Implementation

The participants in the Acceptor-Connector pattern can be decomposed into three layers:

+   * **Demultiplexing/dispatching infrastructure layer components.** This layer performs generic, application-independent strategies for dispatching events.

+   * **Connection management layer components.** This layer performs generic, application-independent connection and initialization services.

+   * **Application layer components.** This layer then customizes the generic strategies performed by the other two layers via subclassing, object composition, and/or parameterized type instantiation, to create concrete components that establish connections, exchange data, and perform service-specific processing.

Our coverage of the Acceptor-Connector implementation starts with the demultiplexing/dispatching component layer and progresses upwards through the connection management and application component layers.