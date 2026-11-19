![](bbox=[0.28, 0.08, 0.72, 0.29])

FIGURE 6.13 The use of reliability models.

errors remaining meets the objective error rate). This information can indicate where the testing process should be stopped, depending on the ultimate reliability goal of the number of defects remaining per 1000 lines of code.

A typical situation is shown in Figure 6.13. The curved line in this figure represents the probability that a particular number of faults (as measured on the vertical axis) remains in the code at the time indicated by the horizontal axis.

Software fault information is almost always available for software developed in-house. The fault ratio (number of software faults per KLOC) is probably well known and readily available. If not, it can be easily deduced from known size information and testing data. Clearly, any potentially reusable software artifact should be subjected to a severe test of its fault ratio. (Note that detailed reliability information is not likely to be readily available for software that is not developed in-house. It may not even be available for locally developed software if the organization's software development standards do not require the keeping of reliability data.)

In the absence of any information about reliability of the software, it is probably appropriate to assume that it is of the same quality as most other software used for a project. That is, you should assume that its fault ratio is the average for your other systems for similar applications. Be careful when comparing fault ratios between different application domains. There is considerable variation.

Of course, this reliance on statistical information before software is released may raise some ethical issues. We will discuss this briefly at the end of the next section.

# 6.15 A MANAGER'S VIEWPOINT ON TESTING AND INTEGRATION

Even more than in the early stages of the life cycle, a software manager does not want any unpleasant surprises in the testing and integration phase. The testing process should proceed in an organized, systematic way. A manager will want to review the test plans and some of the test data before testing starts. He or she will also want to make sure that the requirements traceability matrix is checked, perhaps leaving the responsibility for such