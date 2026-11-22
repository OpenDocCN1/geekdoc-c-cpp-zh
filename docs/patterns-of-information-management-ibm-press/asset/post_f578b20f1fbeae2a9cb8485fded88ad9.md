
## Example

MCHS Trading needs to know the characteristics of its high-valued customers to plan its investments and sale campaigns going forward.

## Forces

- Organizations are complex—They have many different systems, activities, departments, and information collections. The detail is too much for any one person to comprehend.

- Different views provide insight—A decision maker often needs to see the same information summarized and visualized in different ways to fully understand a complex situation.

- Trends matter—To understand how well you are doing, it is necessary to understand the current situation and how that compares with past performance.

- Operational systems maintain the current state of the business—How is the past represented?

## Solution

Provide decision makers with consolidated and summarized information about their organization’s activity that covers the current state and how this state has been achieved over time.

This information can be extracted and visualized in multiple ways, allowing the decision maker to explore and understand the current state of the business and how it is changing over time. This capability is provided to the decision maker using an INFORMATION REPORTING PROCESS running in an APPLICATION NODE. Typically, the information that the information reporting process is using is provisioned through an INFORMATION MART.

## Consequences

### Benefits:

- Performance reporting provides a view on how the organization is operating today with a historical perspective that shows whether particular aspects of the business are trending up or down.

### Liabilities:

- The performance reporting solution is dependent on the information that is supplied to it. If this is inaccurate, out of date, or incomplete, then the results will be misleading.

## Example Resolved

MCHS Trading introduces a new information node called Decision-Center to provide management reports. This includes the high-value customer report. Because this report is used many times, there is a monthly Information Movement process that extracts the relevant information from the Reporting Hub and builds a new entry in an information collection for the high-value customer report. The MCHS Trading employees can retrieve the high-value customer report for the current month or preceding months through the Reporting Hub’s user interface, which is responsible for ensuring that the requesting person is authorized to access it.

## Known Uses

Performance reporting solutions are typically provided through business intelligence packages.

## Related Patterns

The HISTORICAL SYSTEM OF RECORD solution provides summarized information about an organization’s operation.

The INFORMATION MART provides information formatted to support performance reporting.

## Operational Analytics

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_661_0.png)

## Context

An information centric organization is concerned with the efficient and accurate use of information.

## Problem

An organization wants to classify and react in real time to patterns of use that suggest an opportunity or a threat to the organization.

## Example

MCHS Trading wants to detect when its stock of each type of product should be replenished. The time interval and order size is different for every product and demand fluctuates based on season, weather, and fashion. Currently, MCHS Trading relies on the skill of its buyers to determine when to reorder more stock before it runs out.

## Forces

- Outcomes are caused by many events intersecting events—Often, it takes information about the events and likely causes and effect to be collected over time to be able to detect the key predictive indicators.

## Solution

Using historical data, determine the patterns of events and actions that preceded either a good or bad outcome. Add monitors to the information processes to detect these patterns and take the appropriate actions.

## Consequences

### Benefits:

- Operational analytics can handle a volume of decisions far beyond the capacity of an organization’s employees. This means they can be far more granular in their treatment of each business transaction.

### Liabilities:

- The hardest part of operational analytics is building an effective analytics model. This requires the right information to be collected, for long enough for the patterns to emerge, plus a skilled DATA SCIENTIST to tease these patterns out.

## Example Resolved

MCHS Trading uses data from the Reporting Hub to work out which factors affect the demand for each of its products. They then set a reorder threshold for each product in the Shipping application. It generates a request to purchase more stock when this threshold is reached when fulfilling an existing order. The threshold is a combination of how often the product is ordered and how long it takes to restock.

## Known Uses

Operational analytics is sometimes called real-time analytics, or predictive analytics. The results or insights may be incorporated into user dashboards or reports to support operational business processes.

## Related Patterns

The INFORMATION PATTERN DISCOVERY PROCESS describes an offline process for creating an analytics model. This is a model that looks for patterns in the organization’s information that predict a particular outcome. Analytics models are typically used for scoring and classifying information.

The INFORMATION DECISION DEFINITION PROCESS describes another offline information process for creating decision models. These models combine analytics models and business rules to create a step in a process that can make a decision, or prediction, about the next step to take in an activity.

The INFORMATION PATTERN DETECTION PROCESS is the online information process that is able to run either an analytics model or a decision model. It may run in a batch mode, using historical information or operating in real time as activities are occurring.

## Next Best Action

## Context

An information centric organization is concerned with the efficient and accurate use of information. In particular, it wants to provide exemplary service to its customers.

## Problem

An information user needs immediate and reliable advice on the next best action to take.

Typically, an information user is in a situation where he or she has to make a decision in a very short period of time and the information needed to investigate the alternatives is diverse and voluminous, making it impractical to perform detailed research manually.

## Example

When a customer contacts the MCHS Trading call center, the customer service representative needs to quickly establish why the customer is calling, what has happened recently in the customer's dealings with the organization, and, as a consequence, the next best action to take to increase the customer's satisfaction and loyalty in MCHS Trading—and ultimately increase the amount this person is spending with the company.

## Forces

- Satisfaction and loyalty are affected by many factors—The factors that affect customer satisfaction and loyalty are complex and changing.

- Multiple contact points within an organization—An individual may interact with an organization through multiple contact points and on different levels. From an IT point of view, details of customer interactions are dispersed in multiple systems (information nodes).

## Solution

The advice is derived from predictive analytics. It must be delivered in real time to the information user. Some part of the analytics can run inline. However, behind it is an information supply chain that is assembling information and running analytics ahead of time. The results are stored and used to augment the inline analytics.

Figure 9.19 is the logical view of the predictive analytics decision loop that is executed in real time. It is passed the context of the request (such as who the customer is and why he or she is calling). This context is augmented with stored information to drive the decision model. The results of the decision model are fed back to the caller. Once the suggested actions have either been used or rejected, feedback on the actual outcome is stored and fed back into the information used to configure and tune the decision model.
