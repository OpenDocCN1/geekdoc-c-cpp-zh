
![](img/4013b3e9f3f8563c7d49ac3f7af736a1_673_0.png)

Figure 9.21 Information Monitoring solution.

Information events in the original source information nodes need to be purged as part of the information supply chain’s function. This may be as part of the information flow that sends the events toward the centralized information node, or via a regularly scheduled INFORMATION ARCHIVING PROCESS. Using an information archiving process leaves the events in place for a short period of time to enable a local INFRASTRUCTURE OPERATOR to monitor what is occurring in the local information node while still enabling the centralized monitoring.

Each information probe writes the events they detect to a local INFORMATION EVENT STORE to provide a historical view of the events. This store can be accessed through a REMOTE INFORMATION SERVICE to enable a CASCADING INFORMATION SUPPLY CHAIN to consolidate the interesting events into information event stores in a central monitoring information node. This node hosts information processes that review and action the events that are received.

## Consequences

- **Benefits:**
  - Monitoring the consistency, reliability, and quality of information improves the information used by an organization for key decision making, resulting in cost savings, mitigated risk, or potential revenue opportunity. Such monitoring action becomes an aspect of a broader INFORMATION GOVERNANCE PROGRAM.
  - This approach enables detailed information to be collected from a wide range of sources.

## Liabilities:

- An information node that is experiencing failures, or a shortage of resources, may not be able to forward on the information it has gathered at a fast enough rate to avoid being swamped by incoming information.

- There is a time delay between capturing information and processing it. This may be significant for time-sensitive events, in which case it will be better to query the event information directly from the source rather than use information flows to move them into a consolidated information collection.

- Monitoring processes must be kept in sync with changes to business processes and rules, potentially adding time and cost to implement such changes.

## Example Resolved

MCHS Trading sets up INFORMATION PROBES at each of its information nodes to monitor the information processes that contribute to its information supply chains:

- Each information node is monitored for availability.

- Each information node monitors that its information processes complete successfully.

- Every information flow contains an information probe that counts the information payloads it has processed.

- The Order-Tracking information node monitors that orders are being processed in a timely manner.

Each information probe writes the events it detects to a local INFORMATION EVENT STORE. These are consolidated into event stores in the main operator console for MCHS Trading's systems. The availability of the information nodes, and any unexpected event any of them detect is sent to the operator console for review and action. The operator console is an EVENT CORRELATION NODE and is able to filter events and detect common patterns, reducing the load on the infrastructure operator.

## Known Uses

Information monitoring is normally implemented by organizations that have a strong business need (such as regulatory requirements or customer service) to be sure particular types of information are correct. In these environments, it is not sufficient to just monitor for errors. The monitoring must positively demonstrate that all of the right information has been included, from authoritative sources, and it is not contaminated with inappropriate values.

## Related Patterns

The INFORMATION PROBE patterns detail the type of information that could be gathered with store-and-forward provisioning.

The BUFFERED ROUTING information flow pattern describes a mechanism for transferring large amounts of information between information nodes.

The CONSOLIDATING INFORMATION SUPPLY CHAIN pattern describes how to bring information in to the monitoring application.

The EVENT CORRELATION NODE running the INFORMATION MONITORING PROCESS provides an effective implementation for the centralized monitoring hub.

## Summary of Information Solutions

The information solutions described above should be considered as a starter set—there are many more! The important point to remember is that information solutions are always implemented in a brown field environment. So they must integrate with, enhance, or incorporate existing systems and information. Buy-in is often required from a broad range of stakeholders and the state of the existing systems must be carefully considered early in the project to avoid nasty surprises. Most information owners believe their information is better than it actually is. The cause of any information quality problems could be the practices of the information users, poor implementation in the information processes, or an unreliable/missing supply of information. The earlier you know about these issues, the more likely you are able to fix them rather than allowing them to derail the information solution.

## Final Thoughts

Information management is a complex topic. It is deeply rooted in every part of IT, and every person, program, and component plays its part in the correct processing and use of information. A single book cannot capture its richness and variety, but we hope we have provided a framework to think about the issues and to formulate approaches that will deliver value to your organization.

Over time, new patterns will emerge, and we will develop more experience with the existing patterns. To stay in touch with the latest developments, visit us at: https://www.ibm.com/developerworks/mydeveloperworks/groups/service/html/communityview?communityUid=80999d32-11d5-4f68-a06e-6625f3c78233

> "Nothing in life is to be feared, it is only to be understood. Now is the time to understand more, so that we may fear less."
> —Marie Curie

## Glossary

| Topic | Description | Related Patterns |
|---|---|---|
| Activity | A piece of work that is being performed by a person, an IT system, or both. Many activities within an organization are well defined—someone has defined how that type of work will be performed. Well-defined activities have well-defined information needs and are often cost-effective to support with IT systems. However, there are always unexpected events and circumstances that need to be handled by people through ad hoc activities. | INFORMATION PROCESS |
| Adapter | An additional piece of software used to either extract or load information in or out of an information node. | INFORMATION BROKER, INFORMATION TRIGGER |
| Analytics | The use of algorithms and information to characterize a situation. | INFORMATION ANALYTICS NODE |
| Application | A collection of information processes and related information that is supporting an aspect of an organization's activity. | APPLICATION NODE |
| Attribute | A type of property that can be recorded about something. For example, attributes for MCHS Trading's customers could include the customer's name, the customer's address, the customer's demographic details, and so on. | INFORMATION ELEMENT, INFORMATION ENTRY |
| Authoritative source | An information collection that is known to be the best source of a particular type of information. | INFORMATION GOVERNANCE PROGRAM |
| Big data | Large quantities of data that need specialist servers to process because of its volume (amount), velocity (arrival rate), variety (different topics—often unstructured and mixed up), and veracity (quality). | HISTORICAL SYSTEM OF RECORD, MAP-REDUCE NODE, STREAMING ANALYTICS NODE |
| Business information | Information required to operate your organization. | INFORMATION ELEMENT, SUBJECT AREA DEFINITION |
| Business intelligence | Information required to understand and improve how well an organization is operating. It typically combines reporting and analytics. | INFORMATION REPORTING, NEXT BEST ACTION |
| Business transaction | An execution of a request or short-term contract for an external party. | INFORMATION ACTIVITY, DAISY CHAIN PROVISIONING |
| Code Value | A number or letter combination that is short-hand for a phrase, or option. Code Values are used to create consistency in how attribute values are recorded, enabling decision making, validation, and language translation around the attribute. | LOOKUP TABLES, INFORMATION CODE, INFORMATION VALUES PROFILE |
| Consolidation | The collecting together of information from multiple sources. | INFORMATION FLOW |
| Context | A description of the relevant aspects of the environment from where information is collected. This may include details of the people involved, what activity they were performing, where and when it happened, and the assumptions that were made. | INFORMATION CONTEXT |
| Coverage | The set of attributes that are supported by an information collection, relative to the possible attributes that an organization believes is useful for that subject area. | LOCAL COVERAGE, CORE COVERAGE, EXTENDED COVERAGE, COMPLETE COVERAGE |
| Data | A set of facts that has not yet been understood, classified, correlated, and stored within an organization’s information collections. | INFORMATION ELEMENT |
| Data mart | A collection of information organized in a dimensional structure to support a specific use case, or related use cases. It can be thought of as a subset of a data warehouse that has been extracted for a specific purpose. | INFORMATION MART |
| Data set | A logical collection of information. | INFORMATION COLLECTION |
| Data warehouse | A database that is configured to support large set-based queries that are typical of business intelligence activities such as analytics and reporting. | INFORMATION WAREHOUSE |
| Database | A collection of related tables of information stored in a special-purpose server—called a database server. | INFORMATION STORE |
