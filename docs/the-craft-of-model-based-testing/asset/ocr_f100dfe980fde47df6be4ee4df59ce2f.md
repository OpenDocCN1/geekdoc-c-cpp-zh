![](bbox=[0.18, 0.11, 0.83, 0.45])

# Figure 19.11 Model-based testing workflow.

The workflow for model-based testing is extended in the way shown in Figure 19.11. When applying MBT for a testing campaign, the flow shown in Figure 19.10 is extended by two crucial steps to be performed at the beginning of the campaign: a test model has to be developed, and its elements need to be traced back to the requirements. This is a manual step, but as a return of investment, test case identification, test data computation, and test procedure generation are performed in an automated way. For safety-critical or business-critical applications, these changes in the workflow need to be well understood and documented in the quality management system of the enterprise.

Finally, it is necessary to point out that MBT engineers need the appropriate skills for developing test models. Modeling requires some abstraction capabilities that are not needed when programming test scripts. These abstractions need to target the right level: if too low, test models will turn out to unnecessarily complex and therefore hard to validate and difficult to maintain over multiple regression-testing campaigns. If the level of abstraction is too high, important behavioral aspects of the SUT may be lost, and, consequently, the resulting test procedures will not have sufficient test strength to uncover critical implementation errors.

It should be pointed out, however, that taking care of these critical aspects results in significant returns of investments: