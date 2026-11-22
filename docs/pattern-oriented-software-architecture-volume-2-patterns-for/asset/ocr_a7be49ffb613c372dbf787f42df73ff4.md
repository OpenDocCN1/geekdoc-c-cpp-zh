In the synchronous scenario, the connector combines the connection initiation and service initialization phases into a single blocking operation. Only one connection is established per thread for every invocation of a connector's connection initiation method.

# Scenario III: The collaborations among participants in the asynchronous connector scenario are also divided into three phases:

+   • Connection initiation phase. To connect a service handler and its peer service handler asynchronously, an application invokes the connector's connection initiation method. As with the synchronous Scenario II, the connector initiates the connection actively.

Unlike Scenario II, however, the connection initiation request executes asynchronously. The application thread therefore does not block while waiting for the connection to complete. To receive a notification when a connection completes, the connector registers itself and the service handler's transport handle with the dispatcher and returns control back to the application.

+   • Service handler initialization phase. After a connection completes asynchronously, the dispatcher notifies the connector's connection completion method. This method cleans up any resources allocated to manage the pending connection, then it calls the service handler's activation hook method to perform service-specific initialization.

+   • Service processing phase. After a service handler is activated, it performs application-specific service processing using data exchanged with its connected peer service handler. This phase is similar to the service processing phases described in Scenarios I and II.

Note in the following figure how the connection initiation phase in Scenario III is separated temporally from the service handler initialization phase. This decoupling enables multiple connection initiations and completions to proceed concurrently, thereby maximizing the parallelism inherent in networks and hosts.