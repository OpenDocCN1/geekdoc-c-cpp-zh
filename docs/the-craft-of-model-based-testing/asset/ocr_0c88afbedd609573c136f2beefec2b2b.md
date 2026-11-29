![](bbox=[0.16, 0.12, 0.84, 0.34])

Figure 14.1 Yest process view for the Insurance Premium Calculation.

Smartesting personnel created a model of the “Insurance Premium Calculation” as a business process with three tasks in Figure 14.1. In the first task, the user enters the client’s age and at fault claims in the Register client task to determine the client’s eligibility. As per the problem statement, people younger than 16 or older than 90 are not eligible, as well people having more than 10 “at fault” claims are not eligible. In the second task (Register client supplementary data), the information about students and drinking habits is requested in order to compute possible reductions for being a goodStudent and nonDrinker. The third task (Insurance Premium Calculation) computes the final insurance premium amount.

The Register client task uses the decision table in Figure 14.2 to determine coverage eligibility. This table is read from top to bottom. For an age older than 90 years, the second line applies with no consideration of the value of “At fault” claims, so the customer is not eligible.

The calculation process of the insurance premium is presented by a decision tree, as depicted in Figure 14.3. It models all calculation values needed to correctly apply the business rules. The decision tree complements the process view illustrated in Figure 14.3 and is associated with the task named “Insurance Premium Calculation” in the business process.

Yest generates test cases based on different test selection criteria (decision tree or table coverage) or by adding test scenarios manually. In this example, we generate test cases to cover the business rules defined in the calculation values as part of the business process and the decision table and tree. Based on the calculation values expressed in the decision tree, the tool automatically calculates the final amount of the insurance premium. If the client is eligible, the tool generates a test with two other steps where the supplementary data is requested for the Insurance Premium Calculation, and then the insurance premium is calculated.

The test cases can then be automatically published into a test repository, or to an excel spreadsheet. The final test cases produced are listed in Table 14.1.