# # Case Study 13.14 Extracting the Control Classes: The MSG Foundation Case Study

Control classes are generally as easy to extract as boundary classes because each nontrivial computation is almost always modeled by a control class, as stated in Section 13.8. For the MSG Foundation case study, there is just one computation, namely, estimating the funds available for the week. This yields the initial control class Estimate Funds for Week Class shown in Figure 13.31.

The next step is to check all three sets of classes: entity classes, boundary classes, and control classes. Careful examination of the classes yields no obvious discrepancies. Having completed class extraction, we now return to the Unified Process.

# # Case Study 13.15 Use-Case Realization: The MSG Foundation Case Study

A use case is a description of an interaction between an actor and the software product. Use cases are first utilized at the beginning of the software life cycle, that is, in the requirements workflow. During the analysis and design workflows, more details are added to each use case, including a description of the classes involved in carrying out the use case. This process of extending and refining use cases is called use-case realization. Finally, during the implementation workflow, the use cases are implemented in code.

This terminology is somewhat confusing, because the verb realize can be used in at least three different senses:

+   - Understand ("Harvey slowly began to realize that he was in the wrong classroom").
+   - Receive ("Ingrid will realize a profit of $45,000 on the stock transaction").
+   - Accomplish ("Janet hopes to realize her dream of starting a software development organization").

In the phrase realize a use case, the word realize is used in this last sense; that is, it means to accomplish (or achieve) the use case.

An interaction diagram (sequence diagram or communication diagram) depicts the realization of a specific scenario of the use case. We first consider the use case Estimate Funds Available for Week.