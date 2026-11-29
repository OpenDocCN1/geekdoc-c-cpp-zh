![](bbox=[0.39, 0.09, 0.6, 0.15])

# Figure 5.11: Accessing Actor Lifetime from the Event Graph

However, we cannot set the value for it, as it is read only . We did, however, add BlueprintReadWrite to ActorLevel , enabling it to be accessed and used, as well as set from the Event Graph .

![](bbox=[0.29, 0.27, 0.71, 0.53])

# Figure 5.12: Accessing Get Actor Level and Set Actor Level in the Event Graph

+   7. Select Set Actor Level. This allows us to get a Set Actor Level node in the Event Graph and thus we can set its value from in the default Blueprint, using, for instance, Event Begin Play as follows.

![](bbox=[0.26, 0.66, 0.74, 0.77])

# Figure 5.13: Setting Actor Level to a Value of 1 with Begin Play

This makes it possible not only to manipulate data in C++, but also in the Blueprint. To summarize: