![](bbox=[0.156, 0.108, 0.843, 0.382])

Figure 9.5 Use case diagram for the Windshield Wiper.

Development based on use case definition is strictly a bottom-up, behavior-based approach. How many use cases are necessary (or even sufficient) is an unavoidable question. The agile development answer is when the customer/user is satisfied with an existing set of use cases, but this may or may not meet the needs of developers and system testers. There are better answers, based on some notion of model coverage. Consider a set of following use cases that covers (choose a level or a combination of levels):

+   - All system level inputs
+   - All system level outputs
+   - All classes
+   - All messages
+   - All possible preconditions
+   - All possible postconditions

UML allows connections among use cases in a use case diagram. For example, one use case may use another, or a use case may extend (be a special case of) another. One problem with the use case diagram is that it does not scale up very well when many use cases are necessary.

# 9.1.2 Activity Diagrams

The UML activity diagram provides a closer look at the implementation of a single use case. The most interesting part of an activity diagram is the use of partitions, also called swim lanes (as adapted in Swim Lane EDFNs), to show the devices or