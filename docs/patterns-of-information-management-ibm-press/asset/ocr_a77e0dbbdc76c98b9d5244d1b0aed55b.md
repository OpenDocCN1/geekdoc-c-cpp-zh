# Problem

A single business transaction is supported end-to-end by information processes from multiple information nodes. How is this work coordinated?

This often occurs when the organization has many specialized applications. Each application implements part of the required processing and then needs to initiate another information process to continue the work.

# Example

When the E-Shop application creates a new order, it must be passed to the Shipping application to fulfill the order.

# Forces

+   - Applications are typically implemented in an independent fashion—Particularly packaged applications because they are to be sold into many organizations and need to operate independently.

+   - Organizations operate in silos—As organizations grow, they need to be split into independent operating units to make the work manageable. Applications are often implemented to support just one part of an operating unit. The people working within the operating unit are specialists and are unaware how the rest of the organization operates.

+   - Information processes are implemented with assumptions on how their information is managed—For example, E-Shop may assume a person with an entry in its customer details information collection is registered to use the E-Shop application. These assumptions limit how much information can be consolidated and changed.

+   - Applications may not be easy to integrate with other systems—For example, they may not have externally callable interfaces to provide access to the information processes and information collections. As such, integration middleware is needed to connect them to the organization's information supply chains.

# Solution

Pass control of the work for the business transaction between the information processes in a similar way that a baton is passed between runners in a relay.

The original information process should raise an information event to trigger the new information process. This event is raised through a TRIGGERING INFORMATION SERVICE.

Figure 4.8 shows how this works.