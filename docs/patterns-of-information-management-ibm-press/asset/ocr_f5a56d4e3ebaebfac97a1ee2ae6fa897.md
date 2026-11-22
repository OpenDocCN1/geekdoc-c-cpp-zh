+   - Big data information processing nodes—For storing and managing large volumes of analysis information
+   - Analysis information nodes—Specialized nodes for analytics

These pattern descriptions also include suggestions for appropriate types of middleware (computer software that provides some level of capability beyond the basic computer operating system) to implement the information node. Middleware plays an important role in the success of an information supply chain. It simplifies the work to support resilience, quality, recoverability, scalability, and security of individual components such as information nodes and information flows, freeing up the development team to focus on delivering the end-to-end business value of the information supply chain.

# Table 5.19 Information Node Patterns Summary

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Icon] | INFORMATION NODE | What is the appropriate IT infrastructure to host information collections and information processes? | Related information processes and information collections should be hosted together in a server. |

# Information Node

# Context

You are designing an information supply chain and have a view on the information processes and information collections that are involved. The next question to consider is what type of IT infrastructure they should run on. This may be IT infrastructure that already exists or new.

This pattern language does not go into depth on how to design IT infrastructure for an information supply chain, but it does cover the basic notions of where information and the processes that operate on it are located because it affects the availability and efficiency of the information supply chains.

# Problem

What is the appropriate IT infrastructure to host information collections and information processes?