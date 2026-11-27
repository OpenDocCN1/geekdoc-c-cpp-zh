
### 3.1 Factors influencing software architectures

The architect is influenced by several factors when building the architecture of the system, including:

- **Stakeholders:** a stakeholder is anyone who has a stake in the success of the system. The problem is that each stakeholder has his own goal and concern when building the system. Documenting the requirements and capturing the system’s qualities is beneficial for the stakeholder. Here, the role of the architect is to capture all the requirements that do not explicitly appear and referee all the conflicts that frequently appear. Early engagement of stakeholders allows the architect to understand the constraints of the task, manage expectations, negotiate priorities, and make tradeoffs. So the most valuable advice that should be given to the architect is: know your stakeholder [1].

- **The development of business environment:** the architecture of the software can be formed by the business/mission concerns such as: time-to-market, use of legacy system, cost, plans for long-term infrastructure and many other factors that influence the organization, so the architect must know these factors [6].

- **The technical environment:** here, the technical environment means all the technical parts that exist at the time the architecture is to be designed. These technical parts are what determine the new technology to be assembled and added to the infrastructure and that is why this particular factor is always changing. Technical parts include: patterns and styles, social networking, and aspect-oriented programming [6].

- **Professional background and experience of the architecture:** architects always make choices according to their past experience that is why architects must have certain knowledge and skills and this is why an architect’s choices might be influenced by experience and training [1, 6].

The architecture will affect the experience and knowledge of the architect and in some cases it will affect the technical environment that is used to improve the system. That is what is called the cycle of influence. All the factors that affect the architecture when building the system get affected by the architecture when the system is finally built. Figure 1 represents the Architecture Influence Cycle (AIC).

![](img/c6b1bfa9df48bd78e0ae00d345623c12_164_0.png)

Figure 1. Architecture Influence Cycle as defined by Kazman et al. [1]

To summarize, architecture is more than the technical environment and the functional or non-functional requirements. All factors that were described earlier must work as a unit that affects the architecture and the system architect must be aware of that in order to be a competent architect.

The two principles in building any software architecture are [7]:

- The quality attributes that drive the software architecture
- Architecture centric activities, a method of software architectural design. The main goal of it is helping the software development team to build the architecture of the entire system in an iterative way through its life cycle.

## 4 Software architecture, Business Goal and Requirements

Software architecture or any solution of it cannot be designed well without the understanding of the business goals, qualities and the relationship between them, which makes the relationship a very critical part in designing any system.

### 3.2 Factors influenced by software architectures

Once the architecture is completed and the system is built, both will affect the technical environment, the business goals and social experience. The architecture also affects the requirements of the stakeholder by giving the customer the chance to receive a more reliable system and certainly with a fewer defects so the requirement must have a way of being negotiated rather than just being an order. All in all, it must be noted that the architect is affected by the architecture he built. If the architect built the architecture for any system and it worked, he will repeat it again on the future. On the other hand, he will avoid it if it failed. This shows that

- Functional requirements: these requirements state what the system should do, and how to react at runtime events.
- Quality attribute requirements: this type of requirements determines the qualification of the functional requirements of the overall system.
- Constraints, which are the architect's design decisions such as the specific programming language that is used through building the system.

According to these types of requirements, the architecture has its response to each type of them as follows:

- Functional requirements are satisfied by assigning responsibilities throughout the design or to specific architectural elements. Assigning responsibilities means building the early design decisions.
- Quality attribute requirements are satisfied by various structures designed to the system, and the behaviors and interactions that populate that structure.
- The constraints are satisfied by accepting the design decisions.

The architectural design is affected by three types of requirements described in figure 2.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_165_0.png)

Figure 2. Influences of requirements on Architectural design.

The main point is, structuring the architecture needs these three types of requirements, not just the functionality requirements.

### 4.2 Business goals and software architecture

Business goals shape the architecture. The architect makes sure that the system architecture has high performance, reliability and security which are suitable to the business goals that are built upon them [8].

The architect needs to know the system's business goals because these goals are what determine the quality attribute requirements of the system and that helps architect to design the architectural decisions of the system. This will be defined later on in this paper. Knowledge of business goals enables the architects to know the tradeoffs and discard the requirements that are useless for the system.

Each organization has its own business goals for the system under development. Ideally, the system will satisfy the business goals and it is the responsibility of the architect to design a system that is able to do that.

Building a design based on business goals is done through a method that is used to generate, prioritize and refine the quality attribute scenarios before the software architecture is completed. This is what is called QAW (Quality Attribute Workshop). The scenarios in this method help us to better describe quality attributes [1].

The stakeholders are connected to the QAW early in the life cycle in order for the stakeholders to discover quality attributes. This method increases the communication between stakeholders, clarifies quality attributes and decides the early design decisions which are applied to the system. Design concepts play an important role in designing any software architecture and they are applied on the architecture design processes. For instance, the main decisions are: the main approach for structuring the system, the strategy that is going to be used to control the system, the style that is going to be used to build the software architecture, how to evaluate the architecture, and how it should be documented. [6].

### 4.3 Business goals and qualities

Business goals are quality attributes the system is expected to achieve such as cost, schedule, and time-to-market. For example, time-to-market can be achieved by reusing some elements or deploying a subset of the system, while the goal cost can be achieved through having a budget for the development effort which must not be exceeded. The idea is that different architectures will need different development costs. For instance, an architecture that needs technology that does not exist in the organization will be more costly than one that takes advantage of assets already in house. An architecture that is highly flexible will typically be more costly to build than one that is strict [9].

## 5 RESULT

The factors that affect the entire system and its quality are described in previous section. This section describes the relationship between AIC and quality attribute (which is the result of this work). Figure 3 concludes this relation; it describes how the architect receives these factors and operates on them to achieve high quality products.
