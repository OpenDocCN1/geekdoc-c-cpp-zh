| Reason for Test Case | Input Values | Expected Output | Observed Output |
|---|---|---|---|
| Underweight case | 110, 67.5 | Your body mass index is 16.9723. Interpretation and instructions: Underweight: Have a milk shake. | |
| Normal case | 120, 63 | Your body mass index is 21.2547. Interpretation and instructions: Normal: Have a glass of milk. | |
| Overweight case | 145, 62 | Your body mass index is 26.518. Interpretation and instructions: Overweight: Have a glass of iced tea. | |
| Obese case | 176.6, 60 | Your body mass index is 34.4861. Interpretation and instructions: Obese: See your doctor. | |
| Negative weight | −120, 63 | Invalid data: weight and height must be positive. | |
| Negative height | 120, −63 | Invalid data: weight and height must be positive. | |

Implementing a test plan does not guarantee that a program is completely correct. It means only that a careful, systematic test of the program has not demonstrated any bugs.

# Tests Performed Automatically During Compilation and Execution

Once a program is coded and test data has been prepared, it is ready for compiling. The compiler has two responsibilities: to report any errors and (if there are no errors) to translate the program into object code.
Errors can be syntactic or semantic. The compiler finds syntactic errors. For example, the compiler warns you when the reserved words are misspelled, identifiers are undeclared, semicolons are missing, and operand types are mismatched. But it won't find all of your typing errors. If you type > instead of <, for example, you won't get an error message; instead, you will get erroneous results when you test the program. It's up to you to design a test plan and carefully check the code to detect errors of this type.