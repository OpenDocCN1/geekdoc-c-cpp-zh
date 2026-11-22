# Solution

Using historical data, determine the patterns of events and actions that preceded either a good or bad outcome. Add monitors to the information processes to detect these patterns and take the appropriate actions.

# Consequences

# Benefits:

+   Operational analytics can handle a volume of decisions far beyond the capacity of an organization’s employees. This means they can be far more granular in their treatment of each business transaction.

# Liabilities:

+   The hardest part of operational analytics is building an effective analytics model. This requires the right information to be collected, for long enough for the patterns to emerge, plus a skilled DATA SCIENTIST to tease these patterns out.

# Example Resolved

MCHS Trading uses data from the Reporting Hub to work out which factors affect the demand for each of its products. They then set a reorder threshold for each product in the Shipping application. It generates a request to purchase more stock when this threshold is reached when fulfilling an existing order. The threshold is a combination of how often the product is ordered and how long it takes to restock.

# Known Uses

Operational analytics is sometimes called real-time analytics, or predictive analytics. The results or insights may be incorporated into user dashboards or reports to support operational business processes.

# Related Patterns

The INFORMATION PATTERN DISCOVERY PROCESS describes an offline process for creating an analytics model. This is a model that looks for patterns in the organization’s information that predict a particular outcome. Analytics models are typically used for scoring and classifying information.

The INFORMATION DECISION DEFINITION PROCESS describes another offline information process for creating decision models. These models combine analytics models and business rules to create a step in a process that can make a decision, or prediction, about the next step to take in an activity.

The INFORMATION PATTERN DETECTION PROCESS is the online information process that is able to run either an analytics model or a decision model. It may run in a batch mode, using historical information or operating in real time as activities are occurring.