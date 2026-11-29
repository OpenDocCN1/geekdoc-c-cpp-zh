# Table 16.6. (Continued) (Reformatted) Traceability Matrix of Decision Coverage

| Decision Conditions | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| Decision/Insurance Check' | Decision 'More than 10 claims/Condition (At fault claims in Entered Data' Variable = More than 10) is false | | | | X | X | X | X |
| Decision/Insurance Check' | Decision 'More than 10 claims/Condition (At fault claims in Entered Data' Variable = More than 10) is true | X | X | | | | | |
| Decision/Insurance Check' | Decision 'Non-drinker'/Condition (Non-drinker in Entered Data' Variable = true) is false | | | | | X | | |
| Decision/Insurance Check' | Decision 'Non-drinker'/Condition (Non-drinker in Entered Data' Variable = true) is true | | | | X | | X | X |
| Decision/Insurance Check' | Decision 'Older than 65'/Condition (Age in Entered Data' Variable >= 65) is false | | | X | | | | |
| Decision/Insurance Check' | Decision 'Older than 65'/Condition (Age in Entered Data' Variable >= 65) is true | | | | X | X | X | X |

The complete reports of Traceability Matrix information are summarized in a test suite report (copied in Table 16.7).

Conformit provided test cases for different alternative configurations of test generation. Results are summarized in Tables 16.7 and 16.8. The two sets of test cases show some of the flexibility in test case generation and illustrate the difference in generating the most compact test suite with least tests and test steps versus a test suite complying with a well-established conformance testing standard ISO-9646 (ISO 1991). Table 16.9 lists a second set of ten test cases that are comparable with the well-established conformance testing standard ISO-9646. Table 16.10 contains a detailed view of one of the test cases in Table 16.9. In the third test set provided, all combinations of input data were selected generating 64 tests.