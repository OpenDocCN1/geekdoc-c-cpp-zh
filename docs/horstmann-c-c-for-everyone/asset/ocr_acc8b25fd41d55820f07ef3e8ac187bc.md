Never point an arrow inside another branch.

There is one issue that you need to be aware of when drawing flowcharts. Unconstrained branching and merging can lead to “spaghetti code”, a messy network of possible pathways through a program. There is a simple rule for avoiding spaghetti code: Never point an arrow inside another branch. To understand the rule, consider this example: Shipping costs are $5 inside the United States, except that to Hawaii and Alaska they are $10. International shipping costs are also $10. You might start out with a flowchart like the following:

![](bbox=[0.68, 0.09, 0.89, 0.2])

Spaghetti code has so many pathways that it becomes impossible to understand.

![](bbox=[0.32, 0.29, 0.81, 0.57])

Now you may be tempted to reuse the “shipping cost = $10” task:

![](bbox=[0.32, 0.65, 0.81, 0.92])