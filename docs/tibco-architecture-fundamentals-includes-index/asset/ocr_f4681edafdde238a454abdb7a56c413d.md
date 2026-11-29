+   - Syntactic validation: Checking the format of the supplied information. With XML the process involves validating the XML against its defining schema.
+   - Self-consistency checks: Comparing data elements against one another for logical consistency. For example, is the requested delivery date on an order on or after the order placement date?
+   - External reference checks: Determining whether the data correspond to information saved in some system. Does the supplied customerID match one in the customer database?

# Where to Validate Impacts Coordination Pattern Selection

Looking at the example in Figure 17-4, there are multiple points within this process at which the information in the initial service request might be validated. The design question is: Where is the optimal place for validation?

A good rule of thumb is to perform validation as close to the origin of the information as possible. This is because correcting the information is generally easier the closer you are to the source. Based on this

![](bbox=[0.105, 0.53, 0.85, 0.92])

Figure 17-4: Possible Points of Validation in a Front-to Back Dialog