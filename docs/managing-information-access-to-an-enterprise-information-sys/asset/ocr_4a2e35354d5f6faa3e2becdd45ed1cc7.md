proxy. External services are imported into the Gateway and made available internally to the enterprise as proxy services . Likewise, internal services are imported into the Gateway and made available as proxy services externally. These services are also published to the relevant UDDI directories where required.

# 7.5 Quality of service for Web services

Quality of service (QOS) refers to the capability of a platform to provide a better service to a selected application.

It is a challenge to build systems that deliver extremely high levels of service because many variables need to be considered. The success of an application depends on scalability, performance, availability, security, and manageability, among other things, and all these are critical considerations if you are to avoid failure.

In terms of Web Services, QOS covers a range of techniques that match the needs of service requestors with those of the service provider's that are based on the network resources that are available.

This section describes some considerations about QOS in a Web service context. It does not discuss the scalability and availability topics, because these issues are inherent to the underlying middleware platform that hosts the Web services. For details of these topics as related to the WebSphere platform see the references in 7.6, “Further information” on page 195.

# 7.5.1 Performance

Often non-functional requirements are overlooked. It can happen that a project manager faces the performance issue only in a production environment when the performance challenge should be considered from the design phase of the project.

One of the major drawbacks of the Web services technology is the performance issue. The great interoperability of Web services is often paid for in terms of the increased time for processing the message. XML parsing is always a heavy job, even as parsers are becoming smarter.

The service designer should consider that service granularity has a significant impact on the response time of Web services and decide on the level of granularity of the functions to be exposed as Web services to avoid unnecessary message exchanges across the Internet.