Formally, a compound statement is a set of multiple statements, but it is a whole entity and works as a single statement grammatically. Whenever a single statement is needed, a compound statement can be used instead as needed. The definition and usage of compound statements are shown in Figure 5.7.

![](bbox=[0.17, 0.19, 0.89, 0.28])

Figure 5.7: Compound statement.

Example 5.3 Role of compound statements
Analyze the role of compound statements in the two programs given in Figure 5.8.

# [Analysis]

In the first program, the condition after “if statement” checks whether 1 is larger than 2. According to grammar rules, the first statement after if is executed if the condition evaluates to true, or skipped otherwise. Hence the first printf statement is not executed and the output is “The second statement.”

The second program uses brackets, thus the “if statement” has two printf statements in its true branch. Hence the output is “The third statement.”

![](bbox=[0.17, 0.53, 0.89, 0.7])

Figure 5.8: Role of compound statements.

# 5.2.3 Example of if statements

Example 5.4 Use if statements to implement result check in the price guessing game
In the price guessing game, the host responds with “too high,” “too low,” or “exactly” for each guess. Suppose the actual price of an item is ¥66 and let value denote the guesses of a participant. Write statements for the result check.