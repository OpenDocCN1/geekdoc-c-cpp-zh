middleware. A broker allows distributed domain objects to find, access, and communicate with each other as if they were collocated, and decouples them within a distributed system so that they can be developed and integrated using diverse technologies in a heterogeneous environment.

The following diagram illustrates the use of the Broker-based communication middleware for the presentation and business process layers of the system. This diagram assumes that domain objects within a layer are collocated. The remote interaction between other layers of the system or between domain objects of the same layer is organized correspondingly.

![](bbox=[0.25, 0.35, 0.88, 0.7])

We implement the Broker-based communication middleware for the system using the CORBA Component Model (CCM) [OMG02]. The CCM is communication middleware that allows applications to invoke operations on component instances without concern for their location, programming language, hosting platform, or networking protocol.