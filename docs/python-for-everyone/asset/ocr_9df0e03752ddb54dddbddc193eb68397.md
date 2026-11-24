# Figure 5 Flowchart Elements

![](bbox=[0.276, 0.093, 0.895, 0.185])

> Each branch of a decision can contain tasks and further decisions.

The basic idea is simple enough. Link tasks and input/output boxes in the sequence in which they should be executed. Whenever you need to make a decision, draw a diamond with two outcomes (see Figure 6).
Each branch can contain a sequence of tasks and even additional decisions. If there are multiple choices for a value, lay them out as in Figure 7.
There is one issue that you need to be aware of when writing flowcharts. Unconstrained branching and merging can lead to “spaghetti code”, a messy network of possible pathways through a program.
There is a simple rule for avoiding spaghetti code: Never point an arrow inside another branch.
To understand the rule, consider this example: Shipping costs are $5 inside the United States, except that to Hawaii and Alaska they are $10. International shipping costs are also $10.

> Never point an arrow inside another branch.

![](bbox=[0.206, 0.683, 0.483, 0.883])

# Figure 6 Flowchart with Two Outcomes

![](bbox=[0.553, 0.483, 0.906, 0.893])

# Figure 7 Flowchart with Multiple Choices