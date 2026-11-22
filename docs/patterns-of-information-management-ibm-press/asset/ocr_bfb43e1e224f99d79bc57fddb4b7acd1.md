information node that the change occurred. This could be part of an INFORMATION SUPPLY CHAIN.

+   7. This shows an information process using an INFORMATION TRIGGER to start another information process on the information node.

+   8. The SCHEDULING PROCESS uses the SCHEDULED INFORMATION TRIGGER when it is time to initiate an information process.

+   9. The ARCHIVING PROCESS is responsible for removing unwanted information values from the local information collections. The scheduling process initiates this process at regular intervals.

+   10. Whenever the information users want to start a new information process, they may type in a command or select an option from the user interface and this results in a MANUAL INFORMATION TRIGGER starting the desired information process.

+   11. An information process in another information node may use a remote information service to call a TRIGGERED INFORMATION SERVICE hosted locally.

+   12. The triggered information service will use the INFORMATION SERVICE TRIGGER to start the requested information process.

+   13. A remote information service may alternatively call a local information service to access one of the local information collections.

As you can see, most of the work of the information node is in triggering information processes and providing access to information. The distinguishing features of each of the variations of the information node patterns are the type of information processes that they support and the type of information they store in the information collections.

# Consequences

# Benefits:

+   Related information processes and information collections may be collocated, giving efficient operation. The server infrastructure around them enables their availability to be managed.

# Liabilities:

+   An information node takes effort to maintain, so there is often savings to be made by consolidating as many information processes and collections together into a single information node. However, this will increase the criticality of this node and so the cost of change can become high.

Note: Multiple information nodes can be hosted on a single physical machine, or split across a cluster of networked machines.