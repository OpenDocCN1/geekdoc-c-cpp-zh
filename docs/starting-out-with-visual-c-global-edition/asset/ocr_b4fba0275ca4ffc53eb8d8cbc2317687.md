+   ### TOPICS
+   4.1 Decision Structures and the if Statement
+   4.2 The if-else Statement
+   4.3 Nested Decision Structures
+   4.4 Logical Operators
+   4.5 bool Variables and Flags
+   4.6 Comparing Strings
+   4.7 Preventing Data Conversion Exceptions with the TryParse Methods
+   4.8 Input Validation
+   4.9 Radio Buttons and Check Boxes
+   4.10 The switch Statement
+   4.11 Introduction to List Boxes

# ## 4.1 Decision Structures and the if Statement

**CONCEPT:** A decision structure allows a program to perform actions only under certain conditions. In code, you can use the `if` statement to write a simple decision structure.

A control structure is a logical design that controls the order in which a set of statements execute. So far in this book, we have used only the simplest type of control structure: the sequence structure. A sequence structure is a set of statements that execute in the order that they appear. For example, the following code sample is a sequence structure because the statements execute from top to bottom.

```
int ageInYears; ageInDays;
ageInYears = int.Parse(ageTextBox.Text);
ageInDays = ageInYears * 365;
daysLabel = ageInDays.ToString();
```

Although the sequence structure is heavily used in programming, it cannot handle every type of task. Some problems simply cannot be solved by performing a set of ordered steps, one after the other. For example, consider a pay-calculating program that determines whether an employee has worked overtime. If the employee has worked more than 40 hours, he or she gets paid extra for all hours over 40. Otherwise, the overtime calculation should be skipped. Programs like this require a different type of control structure: one that can execute a set of statements only under certain circumstances. This can be accomplished with a decision structure. (Decision structures are also known as selection structures.)