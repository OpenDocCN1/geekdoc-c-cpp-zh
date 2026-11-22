# FIGURE 2.11 The open-source life-cycle model.

![](bbox=[0.22, 0.09, 0.75, 0.31])

and others implement those ideas. As the program expands in functionality, yet other users port the program so that it can run on additional operating system/hardware combinations. A key aspect is that individuals usually work on an open-source project in their spare time on a voluntary basis; they are not paid to participate.

Now look more closely at the three activities of the second informal phase:

+   1. Reporting and correcting defects is corrective maintenance.
+   2. Adding additional functionality is perfective maintenance.
+   3. Porting the program to a new environment is adaptive maintenance.

In other words, the second informal phase of the open-source life-cycle model consists solely of postdelivery maintenance, as shown in Figure 2.11. In fact, the term co-developers in the second paragraph of this section should rather be co-maintainers.

There are a number of key differences between closed-source and open-source software life-cycle models:

+   • Closed-source software is maintained and tested by teams of employees of the organization that owns the software. Users sometimes submit defect reports. However, these are restricted to failure reports (reports of observed incorrect behavior); users have no access to the source code, so they cannot possibly submit fault reports (reports that describe where the source code is incorrect and how to correct it).

In contrast, open-source software is generally maintained by unpaid volunteers. Users are strongly encouraged to submit defect reports. Although all users have access to the source code, only the minority have the inclination and the time, as well as the necessary skills, to peruse the source code and submit fault reports (“fixes”); most defect reports are therefore failure reports. There is generally a core group of dedicated maintainers who take responsibility for managing the open-source project. Some members of the peripheral group, that is, the users who are not members of the core group, choose to submit defect reports from time to time. The members of the core group are responsible for ensuring that these defects are corrected. In more detail, when a fault report is submitted, a core group member checks that the fix indeed solves the problem and modifies the source code appropriately. When a failure report is submitted, a member of the core group will either personally determine the fix or assign that task to another volunteer,