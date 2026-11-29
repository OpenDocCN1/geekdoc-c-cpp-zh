# 6.11.1 Conditional AND (&&) Operator

Suppose that we wish to ensure at some point in an app that two conditions are both true before we choose a certain path of execution. In this case, we can use the && (conditional AND) operator, as follows:

```
if (gender == 'F' && age >= 65)
{
   ++seniorFemales;
}
```

This if statement contains two simple conditions. The condition gender == 'F' determines whether a person is female. The condition age >= 65 might be evaluated to determine whether a person is a senior citizen. The if statement considers the combined condition

```
gender == 'F' && age >= 65
```

which is true if and only if both simple conditions are true. If the combined condition is true, the if statement’s body increments seniorFemales by 1. If either or both of the simple conditions are false, the app skips the increment. Some programmers find that the preceding combined condition is more readable when redundant parentheses are added, as in

```
(gender == 'F') && (age >= 65)
```

The table in Fig. 6.15 summarizes the && operator. The table shows all four possible combinations of false and true values for expression1 and expression2. Such tables are called truth tables. C# evaluates all expressions—which include relational operators, equality operators or logical operators to bool values—which are either true or false.

| expression1 | expression2 | expression1 && expression2 |
|---|---|---|
| false | false | false |
| false | true | false |
| true | false | false |
| true | true | true |

Fig. 6.15 | && (conditional AND) operator truth table.

# 6.11.2 Conditional OR (||) Operator

Now suppose we wish to ensure that either or both of two conditions are true before we choose a certain path of execution. In this case, we use the || (conditional OR) operator, as in the following app segment:

```
if ((semesterAverage >= 90) || (finalExam >= 90))
{
   Console.WriteLine("Student grade is A");
}
```

This statement also contains two simple conditions. The condition semesterAverage >= 90 is evaluated to determine whether the student deserves an A in the course because of a solid performance throughout the semester. The condition finalExam >= 90 is evaluated