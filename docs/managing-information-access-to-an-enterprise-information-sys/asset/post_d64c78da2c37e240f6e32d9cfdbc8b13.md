
## Benefits and drawbacks of the two architecture options

Table 2-5 and Table 2-6 on page 32 list the benefits and drawbacks for the following architecture options:

- Option 1: many J2C services, a service for every back-end transaction
- Option 2: an EIS component framework that uses feature classes, one EIS component service with many feature classes

## Table 2-5 EIS integration option 1: many J2C connector services

| Benefits | Drawbacks |
| :--- | :--- |
| Excellent development tools support in WebSphere Studio Application Developer Integration Edition. | Potential to end up with J2C services for every back-end transaction. Difficult to maintain in a development environment with developers of different skills and levels of experience. |
| Depending on the developer's (or project team) experience and skill level, it is relatively easy to expose a back-end transaction as a J2C service. The steps to create the J2C service are well documented and easy to follow (see Chapter 3: Building CICS ECI enterprise services in the IBM Redbook Exploring WebSphere Studio Application Developer Integration Edition V5, SG24-6200). | Generated services result in many artifacts being created in the development workspace that must be managed, maintained, and placed in source control. |
| Principles of SOA: • Technology neutral: endpoint platform independence • Standardized: standards-based protocols • Composable: enabling automated discovery and usage • Reusable: use of service, not reuse copying of code and implementation • Abstracted: service is abstracted away from the implementation | Skill set of developers. The tool support is excellent, and it abstracts a lot of the Web services technologies from the developers. However, developers can potentially introduce a new set of problems when refactoring the original service definition and implementations (WSDL files, classes, projects, and so on). |
| Increased separation between consumers and providers. | Not a formalized structured development framework that facilitates a disciplined development environment for developers and project teams, across all channels in the enterprise. |
| Ability to map messages (including parts of the request and response message) graphically or by using development tools such as WebSphere Studio Application Developer Integration Edition. For example, if the process that you have created graphically invokes a J2C service, then you can graphically map the request and the response (that is, map from a business process variable to the J2C service variable). | The possibility exists that your organization can end up with hundreds or even thousands of J2C services for every back-end transaction. This scenario can create maintenance and management problems on another layer using another technology. |
| | There is maintenance of exposed J2C services when back-end transaction contracts change (for example, changing a COBOL copy book). |
| | Creates a false sense of security that the tool set does everything. In reality, production systems, including the back-end transactions, are dynamic (new business requirements) and complex (COBOL copybook redefines). |

## Table 2-6 EIS integration option 2: EIS component framework and feature classes

| Benefits | Drawbacks |
| :--- | :--- |
| Component-based architecture. | Proprietary framework that developers have to learn. (Although one can argue that creating implementations using a concrete framework requires very little understanding and learning from developers.) |
| Framework creating a disciplined development environment for developers (managing risk of inexperienced developers or project teams). | EIS component requires effort to analyze, design, and construct. Benefits are realized only after the EIS component has been created. |
| Fewer artifacts (such as WSDL files, classes, deployment-descriptors, projects, and so on) that must be created and maintained. Only one feature class per back-end transaction. | The possibility exists that custom mapper classes might have to be created to map request messages to the EIS system process and response messages from the EIS system process. For example, a business process variable, or parts thereof, must be mapped into either a general data object or another type of object (variable) for the EIS system process. |
| Maintains the benefits of SOA but with components (see "Components with SOA" on page 34). | |
| Greater flexibility to change back-end integration. The EIS component can declaratively use a different J2C connector (for example, if a back-end transaction was changed from an IMS transaction to a JDBC stored procedure). | process. You might have to code this mapping in Java code (using a Java snippet), as opposed to using graphical mapping capabilities when graphically composing a process. |

The architecture for our back-end integration uses option 2 (EIS system process using EIS component framework and feature classes).

## 2.2.3 Components and SOA

One of the most important principles of SOA, and possibly the most widely misunderstood, is that of loose coupling. Today, development productivity is no longer the number one concern of IT management. This fact means either that the original software crisis has been fixed or that it has simply been overtaken by a new, more serious crisis — the crisis of adaptability. The crisis of adaptability moves the priority away from new development to integration and reuse. Table 2-7 and Table 2-8 on page 34 show the potential benefits and drawbacks of components without and with SOA.

## Table 2-7 Components without SOA

| Potential benefits | Potential drawbacks |
| :--- | :--- |
| Economics of scale achieved from reusing available components. | Components are permanently assembled into applications. It is easier to plug-in than to unplug. |
| Software solutions are developed rapidly from existing components. | Lack of post implementation flexibility. |
| Choice of different components yields some pre-implementation flexibility. | |
| Services developed rapidly from existing applications and packages. | Inflexibility behind service interface. |
| Opportunities for reuse and economics of scale. | Existing applications and packages preserve their legacy limitations. |
| Useful path towards further re-engineering. | Concerns about scalability and portability of implementation. |
| | Re-engineering may never happen. |

### Components with SOA

The true potential of components and SOA only really comes when you have both of them. With both, you have:

- Components and services assembled with loose coupling and dynamic recoupling.
- Coherent service interfaces supported by flexible component-based application.
- Service-based approach applies both inside and outside the application.
- Scalable, flexible, on demand solutions.

## 2.2.4 Meta-architecture

The meta-architecture is a set of high-level decisions that strongly influenced the integrity and structure of the EIS system process and EIS component, but is not itself the structure of the overall back-end integration solution. The meta-architecture, through style, patterns of composition, principles, and philosophy, rules out certain structural choices, and guides selection decisions and trade-offs among others.

### Principles

The purpose of this meta-architecture is not to define the principles of a service orientation architecture style but rather to focus on the principles of the EIS process and component.

Key principles for the EIS integration process and component are:

- Stability through interfaces
  - EIS system process and EIS component exposed as services, using a services-based architecture style
  - A service is a window into a business process
- Optimize for the enterprise
  - Enterprise services
  - Enterprise processes
  - Enterprise components
- Utilize standard technologies
  - Services, processes and components must adhere to standards and specifications
- Component base architecture
- Use a framework
  - The same approach as the Template Method design pattern, but applied on a much larger scale. Frameworks are concrete, not abstract.

Note: OO design is more important than any particular implementation technology (such as J2EE or even Java). Good programming practices and sound OO design underpin good J2EE applications. Bad Java code is bad J2EE code. For more information, see Expert One-on-One J2EE Design and Development, Rod Johnson, ISBN: 0-7645-4385-7, also available at: http://www.wrox.com/WileyCDA/WroxTitle/productCd-0764543857.html

### Platform of composition

The architecture is composed of logical layers and physical tiers. Figure 2-2 on page 17 shows a graphical view of the conceptual architecture layers from an enterprise perspective. The EIS system process and EIS component is implemented in the process and component layers, respectively. Table 2-1 on page 14 gives a description of the logical layers that our layered architecture uses.

### Vision

The EIS service, process, and component should deliver on the SOA goals of business agility, on demand computing, loosely coupled components, processes, and services.
