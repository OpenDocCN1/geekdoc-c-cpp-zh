# Example

MCHS Trading wants to implement a NEXT BEST ACTION solution. This uses analytics to offer its customers relevant offers, information, and services depending on their individual interests. MCHS Trading needs to analyze information about its customers’ interests, buying patterns, and channel usage along with the pipeline of new and existing products. This information is dispersed among MCHS Trading’s production systems. Which information node should MCHS Trading use to develop the models that will drive the next best action analytics?

# Forces

+   - High performance requirement—The INFORMATION PATTERN DISCOVERY PROCESS searches for patterns of values in one or more information collections. This processing can take considerable computing resources (memory, CPU, and disk IO) to perform this activity.
+   - Disparate sources of information—The information to be analyzed often originates from a variety of sources.
+   - Specialized tools—Specialized information users called data scientists and business analysts build these models. They need specialized tools that examine, analyze, and visualize the information to allow them to experiment with different algorithms.

# Solution

Provide a dedicated information node to host the specialized analytics tools, and information users, that build analytics models and decision models.

Because existing information nodes are unlikely to support the processing load of the analytical processes, nor have the information stored in an efficient structure for their operation, it is typical to set up a new information node that is dedicated to the analytics processing. This information node is called the information analytics node.

The information analytics node supports two primary information users: the data scientist and the business analyst. Figure 5.62 shows its operation.