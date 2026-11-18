![](bbox=[0.3, 0.08, 0.75, 0.36])

# Fig. 1. C/S Architecture.

Fig. 2 is a simple illustration for B/S architecture. In this diagram, client becomes an http browser. Its responsibility is only to handle page presentation. All the application related computation, include data services, user interface preparation, validations, and business rule computation, etc. are all performed by the application server. The communication protocol in B/S architecture is http. With the request/response/disconnection characteristics of http, B/S architecture can support more clients than C/S does. In fact, B/S architecture is good for remote enterprise applications.

# 3 A/S Design

When time comes to the mobile and cloud world, enterprise computing faces new challenges that C/S and B/S cannot handle. The first issue is that mobile Apps become a new standard for current users. A new standard means users are moving from browsers to Apps. The second issue for the new world is that even though the computing power of mobile devices is good, in enterprise computing data and business rules are highly related to each other. Therefore, a new architecture linking cloud services and mobile Apps becomes very important.

Applying A/S architecture in complex enterprise computing environment, it faces four challenges: (1) Cross-Platform, (2) In-depth Integration, (3) Mobile Security, and (4) Distribution Management [1-4]. Currently, most of mobile App platforms only focus on cross-platform development issues.

In response to the challenges, we propose an A/S architecture as showed in Fig. 3. It contains four components: (1) Mobile OS Container, (2) Pseudo Code, (3) Mobile Middleware, and (4) EAI Middleware.