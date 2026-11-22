# Monitor Object

The Monitor Object design pattern synchronizes concurrent method execution to ensure that only one method at a time runs within an object. It also allows an object's methods to cooperatively schedule their execution sequences.

Also Known As Thread-safe Passive Object

Example Let us reconsider the design of the communication gateway described in the Active Object pattern [369].⁴

![](bbox=[0.05, 0.4, 0.95, 0.72])

The gateway process is a mediator [GoF95] that contains multiple supplier and consumer handler objects. These objects run in separate threads and route messages from one or more remote suppliers to one or more remote consumers. When a supplier handler thread receives a message from a remote supplier, it uses an address field in the message to determine the corresponding consumer handler. The handler's thread then delivers the message to its remote consumer.

4. For an in-depth discussion of the gateway and its associated components, we recommend reading the Active Object pattern [369] before reading this pattern.