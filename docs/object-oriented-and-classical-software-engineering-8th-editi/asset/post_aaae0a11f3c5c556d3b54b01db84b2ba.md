
FIGURE 13.38 A sequence diagram of the realization of the scenario of Figure 13.35 of the Estimate Funds Available for Week use case of the MSG Application case study. This sequence diagram is fully equivalent to the communication diagram of Figure 13.36, so its flow of events is also shown in Figure 13.37.

![](img/9419ba816871e73387125a555808e12e_461_0.png)

- Figure 13.35 is a scenario, that is, one specific instance of the use case of Figure 13.32.
- Figure 13.36 is a communication diagram of the realization of the scenario of Figure 13.35; that is, it depicts the objects and the messages sent between them in the realization of that one specific scenario.
- Figure 13.37 is the flow of events of the communication diagram of the realization of the scenario of Figure 13.35. That is, just as Figure 13.33 is a written description of the Estimate Funds Available for Week use case of Figure 13.32, Figure 13.37 is a written description of the realization of the scenario of Figure 13.35.
- Figure 13.38 is the sequence diagram that is fully equivalent to the communication diagram of Figure 13.36. That is, the sequence diagram depicts the objects and the messages sent between them in the realization of the scenario of Figure 13.35. Its flow of events is therefore also shown in Figure 13.37.

It has been stated many times in this book that the Unified Process is use-case driven. These bulleted items explicitly state the precise relationship between each of the artifacts of Figures 13.33 through 13.38 and the use case of Figure 13.32 that underlies each of them.

## 13.15.2 Manage an Asset Use Case

The Manage an Asset use case is shown in Figure 13.39 and its description in Figure 13.40. A class diagram showing the classes that realize the Manage an Asset use case is shown in Figure 13.41. Initially it was assumed that only one control class was needed (see Figure 13.31). However, Figure 13.41 shows that a second control class, **Manage an Asset Class**, is required; additional control classes may have to be added in subsequent iterations.

![](img/9419ba816871e73387125a555808e12e_462_0.png)

| Brief Description | |
| --- | --- |
| The Manage an Asset use case enables an MSG Foundation staff member to add and delete assets and manage the portfolio of assets (investments and mortgages). Managing a mortgage includes updating the weekly income of a couple who have borrowed money from the Foundation. | |
| Step-by-Step Description | |
| 1. Add, modify, or delete an investment or mortgage, or update the borrower's weekly income. | |

### FIGURE 13.41 A class diagram showing classes that realize the Manage an Asset use case of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_463_0.png)

### FIGURE 13.42 A scenario of the Manage an Asset use case.

- An MSG Foundation staff member wants to update the annual real-estate tax on a home for which the Foundation has provided a mortgage.
- 1. The staff member enters the new value of the annual real-estate tax.
- 2. The information system updates the date on which the annual real-estate tax was last changed.

The normal part of the extended scenario of Figure 13.16 of the use case Manage a Mortgage (and hence of **Manage an Asset**) is reproduced as Figure 13.42. In this scenario, as MSG staff member updates the annual real-estate tax on a mortgaged home and the software product updates the date on which the tax was last changed. Figure 13.43 is the communication diagram of this scenario. Notice that object: **Investment Class** does not play an active role in this communication diagram because the scenario of Figure 13.42 does not involve an investment, only a mortgage. Also, the Borrowers do not play a role in this scenario either. The flow of events is left as an exercise (Problem 13.14). The sequence diagram equivalent to the communication diagram of Figure 13.43 is shown in Figure 13.44.

### FIGURE 13.43 A communication diagram of the realization of the scenario of Figure 13.42 of the Manage an Asset use case of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_464_0.png)

Now consider a different scenario of the use case Manage an Asset (Figure 13.39), namely, the extended scenario of Figure 13.17, the normal part of which is reproduced here as Figure 13.45. In this scenario, at the request of the borrowers, the MSG staff member updates the weekly income of a couple who have an MSG mortgage. As explained in Section 11.7, the scenario is initiated by the Borrowers, and their data are entered into the software product by the MSG Staff Member, as stated in the note in the communication diagram of Figure 13.46. The flow of events is again left as an exercise (Problem 13.15). The equivalent sequence diagram is shown in Figure 13.47.

### FIGURE 13.44 A sequence diagram of the realization of the scenario of Figure 13.42 of the Manage an Asset use case of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_465_0.png)

### FIGURE 13.45 A second scenario of the Manage an Asset use case.

- There is a change in the weekly income of a couple who have borrowed money from the MSG Foundation. They wish to have their weekly income updated in the Foundation records by an MSG staff member so that their mortgage payments will be correctly computed.
- 1. The staff member enters the new value of the weekly income.
- 2. The information system updates the date on which the weekly income was last changed.

Comparing the interaction diagrams of Figures 13.43 and 13.46 (or, equivalently, the sequence diagrams of Figures 13.44 and 13.47), we see that, other than the actors involved, the only other difference between the two diagrams is that messages 1, 2, and 3 involve annual real-estate tax in the case of Figure 13.45 (or Figure 13.44) and weekly income in the case of Figure 13.46 (or Figure 13.47). This example highlights the difference between a use case, scenarios (instances of the use case), and communication or sequence diagrams of the realization of different scenarios of that use case.

Boundary class User Interface Class appears in all the realizations considered so far. In fact, the same screen will be used for all commands of the software product.

### FIGURE 13.46 A communication diagram of the realization of the scenario of Figure 13.45 of the Manage an Asset use case of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_466_0.png)

An MSG staff member clicks on the appropriate operation in the revised menu of Figure 13.48. (The corresponding textual interface, as implemented in Appendices H and I, is given in Figure 13.49.)

## 13.15.3 Update Estimated Annual Operating Expenses Use Case

The use case Update Estimated Annual Operating Expenses is shown in Figure 11.17 with a description in Figure 11.18. A class diagram showing the classes that realize the Use Case Estimated Annual Operating Expenses use case appears in Figure 13.50 and a communication diagram of a realization of a scenario of the use case in Figure 13.51. The equivalent sequence diagram is shown in Figure 13.52. Details of the scenario and the flow of events are left as an exercise (Problems 13.16 and 13.17).

![](img/9419ba816871e73387125a555808e12e_467_0.png)
![](img/9419ba816871e73387125a555808e12e_467_1.png)
![](img/9419ba816871e73387125a555808e12e_467_2.png)

### FIGURE 13.50 A class diagram showing the classes that realize the Update Estimated Annual Operating Expenses use case of the MSG Foundation case study:

![](img/9419ba816871e73387125a555808e12e_468_0.png)

### FIGURE 13.51 A communication diagram of the realization of a scenario of the Update Estimated Annual Operating Expenses use case of the MSG Foundation case study:

![](img/9419ba816871e73387125a555808e12e_468_1.png)

### FIGURE 13.52 A sequence diagram of the realization of a scenario of the Update Estimated Annual Operating Expenses use case of the MSG Foundation case study:

![](img/9419ba816871e73387125a555808e12e_468_2.png)
