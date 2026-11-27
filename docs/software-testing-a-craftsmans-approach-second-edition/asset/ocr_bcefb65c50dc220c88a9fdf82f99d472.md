cases that correspond to extended essential use cases 1, 2, 5, and 6. These will need to be real use cases as opposed to the expanded essential use cases. The difference is that specific countries and dollar values are used, instead of the higher level statements such as “click on a country button” and enter a dollar amount. Deriving system test cases from real use cases is mechanical: the use case preconditions are the test case preconditions, and the sequences of actor actions and system responses map directly into sequences of user input events and system output events. The set of extended essential use cases 1, 2, 5, and 6 is a nice example of a set of regression test cases, because EEUC5 covers four system functions and EEUC6 covers three.

The second level is to develop test cases from all of the real use cases. Assuming that the customer approved of the original expanded essential use cases, this is the minimally acceptable level of system test coverage. Here is a sample system-level test case derived from the real use case based on extended essential use case EEUC3.

| RUC 3 | Normal usage (dollar amount entered tirst) |
| :--- | :--- |
| Actor(s) | User |
| Preconditions | txtDollar has focus |
| Type | Primary |
| Description | The user inputs a U.S. $10 and selects the European Community; the application computes and displays the equivalent: 9.30 euros |
| Sequence | Actor action | System response |
| | 1. User enters 10 on the keyboard | 2. 10 appears in txtDollar |
| | 3. User clicks on the European Community button | 4. Euros appears in lblEquiv |
| | 5. User clicks cmdCompute button | 6. 9.30 appears in lblEqAmount |
| Alternative sequence | Actions 1 and 3 can be reversed, and consequently responses 4 and 6 will be reversed |
| Cross-reference | R3, R4, R5 |
| Postconditions | cmdClear has focus |

| SysTC 3 | Normal usage (dollar amount entered first) |
| :--- | :--- |
| Test Operator | Paul Jorgensen |
| Preconditions | txtDollar has focus |
| Test Operator Sequence | Tester inputs | Expected system response |
| | 1. Enters 10 on the keyboard | 2. Observe 10 appears in txtDollar |
| | 3. Click on the European Community button | 4. Observe euros appears in lblEquiv |
| | 5. Clicks cmdCompute button | 6. Observe 9.30 appears in lblEqAmount |
| Postconditions | cmdClear has focus |
| Test Result | Pass/fail |
| Date Run | January 23, 2002 |