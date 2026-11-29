
## Information Extraction, Caching, and Persistence

Some situations call for additional processing above and beyond simply recognizing business events. Information from events often needs to be extracted and saved for later use. In the order example you might want to capture and retain the information shown in Table 10-1. With this data you can now correlate the initial order with the shipment instructions and shipment notice to determine whether all the ordered items have been shipped.

### State Machine Modeling

It is often useful to have a milestone-level model of the process that is supposed to be executing. Figure 10-3 shows a simple order life cycle that indicates which events mark the transitions between order states (milestones). The state machine model simplifies the recording of past history and depicts the allowed courses of action. As each event comes in, the state machine is updated to reflect the current state. Then the state machine provides a convenient context for interpreting the next event.

![](img/a5bd06048ef97205a9f6cf516fba3841_131_0.png)

### Figure 10-3: State Model of an Order Life Cycle

BusinessEvents provides state machine modeling as part of the Data Modeling extension. This includes UML 1.2 modeling of state machines, the ability to associate the state machine with a concept to represent the concept's life cycle, and the ability to model timeouts (the failure to take a transition within a specified period of time).

### Event Channels

TIBCO BusinessEvents provides a number of configurable channels for sending and receiving events. These include:

- JMS: Send and receive JMS messages, particularly via the TIBCO Enterprise Message Service.
- HTTP, including SOAP: Send and receive HTTP messages.
- TIBCO Rendezvous®: Send and receive TIBCO Rendezvous messages.
- TCP Channels: Connect to data sources not otherwise available through channels.
- Local: Connect to other agents co-located in the same BusinessEvents engine.

The JMS and HTTP channels can, of course, be used to interact with TIBCO ActiveMatrix components, making their full capabilities available to BusinessEvents.

### Rules and Decisions

At the heart of the complex event processor sits a rules engine. Rules have the general form [condition]->[action]. Broadly speaking, the conditions allow you to examine the current event, any previous event in the cache, information in the cache, and the state of state machines. Actions include adding and removing events from the cache; adding, removing, and updating information in the cache; updating the state of state machines; and generating events.

The basic structure of rules, while powerful, is often difficult for nonprogrammers to work with. For this reason, TIBCO BusinessEvents provides the Decision Manager with alternate interfaces for designing rules that are easier for nontechnical personnel to use. It provides a spreadsheet-style format that is familiar to business people, making it easier to write and maintain business rules. The state machine model is another design interface that actually creates rule structures and concept definitions (the states themselves).

### Queries

When situations get complex, sometimes it is difficult to represent a situation in terms of rules and state machines. In such cases it may be simpler to query the information in the cache to determine whether a particular condition exists. Typically, these queries are executed in the rule-processing cycle either as part of the rule evaluation or just prior to rule evaluation.

### Visualization

Complex event processing deals with a large volume of events and extracts higher-level information. Sometimes this higher-level information is used to initiate interactions with other systems (e.g., by generating business events), but at other times it is a human being who needs to be aware of the situation. This is the purpose of the BusinessEvents Views extension. It provides the ability to define user interfaces (typically tables and graphs) that are animated by BusinessEvents-supplied information. These displays are typically used to show real-time status and provide visual alerts for situations requiring action.

## BusinessEvents Solution Roles

### Basic Solution Role of a Complex Event Processor

The most basic solution role for a complex event processor is as a generator of business events that, in turn, drive activity in other solution components (Figure 10-4). These business events are essentially announcements that certain business-relevant events have occurred. These events may drive the execution of a business process managed by a BPM engine, invoke specific SOA services, or simply be inputs to other systems that are part of the solution. The key role here is that the complex event processor is interpreting raw events and generating business-meaningful events.

### Director Role

The other major role that BusinessEvents can play is that of director (Figure 10-5). In this role BusinessEvents is not only recognizing business events but also deciding what actions to take as a result. These actions can range from simply updating a status visualization through orchestrating a complete business process execution. However, a word of caution is advisable here with respect to business processes: It is not easy to understand a business process that is defined by rules. This approach should be taken only when there are so many variations in the business process that it is not practical to represent the process using BPM or Business Works.

![](img/a5bd06048ef97205a9f6cf516fba3841_133_0.png)

### Figure 10-4: Complex Event Processor Solution Role

![](img/a5bd06048ef97205a9f6cf516fba3841_134_0.png)

### Figure 10-5: Complex Event Processor Director Role

## TIBCO BusinessEvents Product Suite

The TIBCO BusinessEvents product suite consists of five products (Figure 10-6). The core product is TIBCO BusinessEvents. It provides basic event processing and UML modeling of concepts and events. It has a rules engine and a data grid that allows data to be distributed across multiple engines. It provides an eclipse-based design environment with an integrated debugger and has several monitoring and management options.

![](img/a5bd06048ef97205a9f6cf516fba3841_134_1.png)

### Figure 10-6: TIBCO BusinessEvents Product Suite

### TIBCO BusinessEvents™ Views

The views extension, which requires the base BusinessEvents product, provides the ability to add real-time displays of objects in BusinessEvents. These displays make it convenient to visualize levels of activity or processing trends and provide a mechanism for using visual alerts to bring attention to exceptions. Figure 10-7 is an example of a BusinessEvents Views display.

### TIBCO BusinessEvents™ Data Modeling

This extension to BusinessEvents adds capabilities in two areas: data modeling and state machine modeling. On the data modeling side, the extension adds the ability to introspect into relational database schema definitions and automatically generate the corresponding BusinessEvents concepts. It also adds template-based queries and the ability to have transactional interactions with databases.

On the state machine end, the extension adds a visual UML 1.2 state machine modeling tool. The resulting state machines are used to model

![](img/a5bd06048ef97205a9f6cf516fba3841_135_0.png)

### Figure 10-7: TIBCO BusinessEvents Views Display Example
