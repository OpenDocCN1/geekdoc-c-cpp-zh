# Creating Nested IFs

The IF function can choose between only two outcomes. When you want the function to choose from three or more outcomes, you can nest IF functions. A nested IF function is when one IF function is placed inside another IF function to test an additional condition. You can nest more than one IF function to test for multiple outcomes.

Figure 8-16 illustrates how one nested IF function is used to determine among three outcomes—whether the home football team won, lost, or tied a game. The first IF function evaluates whether the home team score (stored in cell B1) is greater than the visiting team score (stored in cell B2). If the home team score is higher, Won appears in the cell. If not, the nested IF function evaluates whether the visiting team score is greater than the home team score. If the visiting team score is higher, Lost appears in the cell. Otherwise, Tie appears in the cell.

# Figure 8-16 Example of nested IF functions

Purpose: To determine the outcome of football games for the home team

Logic Scenario: Display Won, Lost, or Tie based on home team and visitor team scores

Formula: Nested IF functions =IF(B1>B2, "Won", IF(B2>B1, "Lost", "Tie") )

Data: cell B1 stores the home team score cell B2 stores the visitor team score

| Data | | Condition1 | Condition2 | Results |
|---|---|---|---|---|
| Cell B1 | Cell B2 | B1>B2 | B2>B1 | (Outcome) |
| 21 | 18 | True | Not evaluated | Won |
| 17 | 24 | False | True | Lost |
| 9 | 9 | False | False | Tie |

Figure 8-17 illustrates how nested IF functions are used to determine among four possible outcomes for a driver's license based on the applicant's age (stored in cell B1). The first IF function (highlighted in green) evaluates whether the applicant is less than 16 years old. If the applicant is younger than 16, Too Young appears in the cell. If not, the formula moves to the first nested IF function (highlighted in blue) and evaluates whether the applicant is 45 years old or younger. If so, 30 appears in the cell as the fee. If not, the second nested IF function (highlighted in red) evaluates whether the applicant is 60 years old or younger. If so, 25 appears in the cell as the fee. Otherwise, 20 appears in the cell as the fee.