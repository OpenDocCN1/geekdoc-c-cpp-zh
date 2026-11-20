![](bbox=[0.153, 0.093, 0.792, 0.542])

Figure 2-2 EIS integration level 3

The architecture discussion for the following paragraphs is focussed level 3 of EIS integration.

The key difference between level 3 and the previously discussed levels is that the EIS service or a J2C service are not called directly or explicitly by any application. Using this level of EIS integration, any application (or any enterprise business process) integrates with a back-end system using a system process that is itself exposed as an service. This system process, referred to as the EIS system process in this discussion, contains all of the back-end system integration rules (including logging, exception handling, routing, transformation, configuration management, versioning, and so on) that usually are implemented and maintained by an application.

As with an integration level 2, the EIS system process is not part of the application. It is a business process that is exposed with Web-services technologies using a service-based architecture style.