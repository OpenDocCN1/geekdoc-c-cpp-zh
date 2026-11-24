As a basic rule in this text, each nested or lower-level item is indented by four spaces. Exceptions to this rule are parameter declarations and statements that are split across two or more lines. Indenting by four spaces is a matter of personal preference. Some people prefer to indent by three, five, or even more than five spaces.

In this book, we indent the entire body of a function. Also, in general, any statement that is part of another statement is indented. For example, the If-Then-Else contains two parts, the then-clause and the else-clause. The statements within both clauses are indented four spaces beyond the beginning of the If-Then-Else statement. The If-Then statement is indented like the If-Then-Else, except that there is no else-clause. Here are examples of the If-Then-Else and the If-Then:

```
if (sex == MALE)
{
    maleSalary = maleSalary + salary;
    maleCount++;
}
else
    femaleSalary = femaleSalary + salary;
```

```
if (count > 0)
    average = total / count;
```

For nested If-Then-Else statements that form a generalized multiway branch (the If-Then-Else-if, described in Chapter 5), a special style of indentation is used in the text. Here is an example:

```
if (month == JANUARY)
    monthNumber = 1;
else if (month == FEBRUARY)
    monthNumber = 2;
else if (month == MARCH)
    monthNumber = 3;
else if (month == APRIL)
    ;
else
    monthNumber = 12;
```

The remaining C++ statements all follow the basic indentation guideline mentioned previously. For reference purposes, here are examples of each.

```
while (count <= 10)
{
    cin >> value;
    sum = sum + value;
    count++;
}
```

```
do
{
    GetAnswer(letter);
    PutAnswer(letter);
} while (letter != 'N');
```

```
for (count = 1; count <= numSales; count++)
    cout << '*';
```