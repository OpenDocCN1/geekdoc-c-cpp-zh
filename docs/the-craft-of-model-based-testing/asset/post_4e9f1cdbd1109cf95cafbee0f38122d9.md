
![](img/0096fa764a08ff27c5cf778d518ab893_294_0.png)

Figure 14.1 Yest process view for the Insurance Premium Calculation.

Smartesting personnel created a model of the “Insurance Premium Calculation” as a business process with three tasks in Figure 14.1. In the first task, the user enters the client’s age and at fault claims in the Register client task to determine the client’s eligibility. As per the problem statement, people younger than 16 or older than 90 are not eligible, as well as people having more than 10 “at fault” claims are not eligible. In the second task (Register client supplementary data), the information about students and drinking habits is requested in order to compute possible reductions for being a goodStudent and nonDrinker. The third task (Insurance Premium Calculation) computes the final insurance premium amount.

The Register client task uses the decision table in Figure 14.2 to determine coverage eligibility. This table is read from top to bottom. For an age older than 90 years, the second line applies with no consideration of the value of “At fault” claims, so the customer is not eligible.

The calculation process of the insurance premium is presented by a decision tree, as depicted in Figure 14.3. It models all calculation values needed to correctly apply the business rules. The decision tree complements the process view illustrated in Figure 14.1 and is associated with the task named “Insurance Premium Calculation” in the business process.

Yest generates test cases based on different test selection criteria (decision tree or table coverage) or by adding test scenarios manually. In this example, we generate test cases to cover the business rules defined in the calculation values as part of the business process and the decision table and tree. Based on the calculation values expressed in the decision tree, the tool automatically calculates the final amount of the insurance premium. If the client is eligible, the tool generates a test with two other steps where the supplementary data is requested for the Insurance Premium Calculation, and then the insurance premium is calculated.

The test cases can then be automatically published into a test repository, or to an Excel spreadsheet. The final test cases produced are listed in Table 14.1.

| | Age ? | At_fault ? | Outcome |
|---|---|---|---|
| 1 | < 16 | | not eligible |
| 2 | > 90 | | not eligible |
| 3 | | > 10 | not eligible |
| 4 | | | eligible |

Figure 14.2 Yest—eligibility decision table for the Insurance Premium Calculation.

![](img/0096fa764a08ff27c5cf778d518ab893_295_0.png)

Figure 14.3 Yest—decision tree for the Insurance Premium Calculation.

### Table 14.1 Concrete Test Cases Published by Yest

| Test Case | Age | Claims | goodStudent | nonDrinker | Expected Premium | Actions | Expected Results |
|---|---|---|---|---|---|---|---|
| 1 | <16 | Any | - | - | Not eligible | Enter client age: 14; Enter client at fault claims: 1; Validate entry | The client is not eligible |
| 2 | >90 | Any | - | - | Not eligible | Enter client age: 98; Enter client at fault claims: 5; Validate entry | The client is not eligible |
| 3 | Any between 16 and 90 | >10 | - | - | Not eligible | Enter client age: 37; Enter client at fault claims: 18; Validate entry | The client is not eligible |

### Table 14.1 (Continued) Concrete Test Cases Published by Yest

| Test Case | Age | Claims | goodStudent | nonDrinker | Expected Premium | Actions | Expected Results |
|---|---|---|---|---|---|---|---|
| 4 | [16-25] | 0 | Yes | Yes | Premium = 775 | Enter client age: 19; Enter client at fault claims: 0; Validate entry; Enter client as a goodStudent; Enter client as a nonDrinker; Insurance Premium Calculation | The client is eligible; The Insurance Premium Calculation is 775, and the offer is registered in the database |
| 5 | [16-25] | 0 | No | | Premium = 850 | Enter client age: 21; Enter client at fault claims: 0; Validate entry; Enter client data as not a goodStudent; Enter client as nonDrinker; Insurance Premium Calculation | The client is eligible; The Insurance Premium Calculation is 850, and the offer is registered in the database |

### Table 14.1 (Continued) Concrete Test Cases Published by Yest

| Test Case | Age | Claims | goodStudent | nonDrinker | Expected Premium | Actions | Expected Results |
|---|---|---|---|---|---|---|---|
| 6 | [25-65] | 1-3 | No | No | Premium = 625 | Enter client age: 43; Enter client at fault claims: 2; Validate entry; Enter client data as not a goodStudent; Enter client as drinker; Insurance Premium Calculation | The client is eligible; The Insurance Premium Calculation is 625, and the offer is registered in the database |
| 7 | [65-90] | 4-10 | No | Yes | Premium = 945 | Enter client age: 74; Enter client at fault claims: 6; Validate entry; Enter client data as not a goodStudent; Enter client as nonDrinker; Insurance Premium Calculation | The client is eligible; The Insurance Premium Calculation is 945, and the offer is registered in the database |

Notice that these are “concretized” test cases with actual values for the client’s age, at fault claims, student, and nonDrinker status. The test cases in Table 14.1 are equivalent to a form of equivalence class testing (see [Jorgensen 2014]).

To conclude, Yest can generate as many test cases as desired by the user. Here the goal was to cover each line of the decision table and to cover each valuation in the decision tree. This set of test cases is extensible and mainly depends on the test objectives to be covered. The decision to cover one aspect or the other of the model is made by the user, commonly based on cost and risk mitigation.

## 14.3 Garage Door Controller Results Using CertifyIt

The CertifyIt tool accepts as input an MBT model, represented by a class diagram, to model the structure of the system under test, and an MBT behavioral modeling language description, such as simplified OCL expressions in the form of pre/postconditions of class operations to model the system’s behavior. Before modeling begins, it is necessary to identify a set of appropriate (to the SUT) test objectives and test selection criteria. The quality of the generated test cases is largely determined by these early choices.

In the CertifyIt process, good practice includes building a Test Objectives Charter (TOC) for the identified test objectives. The TOC will represent the test objectives using two tags: REQ—a high-level requirement identifying the objective and AIM—a refinement of the requirement (see Table 14.3). The TOC for the Garage Door Controller is based on the table of events and states in Table 14.2 and the specification description in Chapter 13.

More concretely, the TOC of the Garage Door Controller, illustrated in Table 14.3, contains the four high-level input events (from Table 14.2) represented as requirements (@REQ), based on the events analysis: control signal, end of down and up track detection, light beam interruption. The Control Signal event can occur in six different contexts (modeled here as states). Elsewhere, this is known as a context sensitive input event in which the same physical event results in different responses based on the context in which it occurs.

| Input Events | Output Events (Actions) | States |
| :--- | :--- | :--- |
| e1: Control signal | a1: Start drive motor down | s1: Door up |
| e2: End of down track reached | a2: Start drive motor up | s2: Door down |
| e3: End of up track reached | a3: Stop drive motor | s3: Door stopped going down |
| e4: Laser beam interruption | a4: Reverse motor down to up | s4: Door stopped going up |
| | | s5: Door closing |
| | | s6: Door opening |

### Table 14.3 Test Objectives Charter

| @REQ | | @AIM | |
|---|---|---|---|
| Control signal | Down | When door is up (state s1) (start drive motor down) | Recover going down (start drive motor down) |
| | Stop | When the door is closing (state s5) (stop drive motor) | Stop going down (stop drive motor) |
| | Down | When the door is stopped going down (state s3) (start drive motor down) | Recover going down (start drive motor down) |
| | Up | When door is down (state s2) (start drive motor up) | Recover going up (start drive motor up) |
| | Stop | When the door is opening (state s6) (stop drive motor) | Stop going up (stop drive motor) |
| | Up | When the door is stopped going up (state s4) (start drive motor up) | Recover going up (start drive motor up) |
| End of up track detection | End of up track reached (stop drive motor) | Unauthorized end of track detection event from states other than Door opening | |
| End of down track detection | End of down track reached (stop drive motor) | Unauthorized end of track detection event from states other than Door closing | |
| Light beam cross | Reverse motor (down to up) | Unauthorized light beam crossed event from states other than Door going down | |
