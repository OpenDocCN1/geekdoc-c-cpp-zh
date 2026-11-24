
the value of a given variable (or expression) against a list of case values and when a match is found, a block of statements associated with that case is executed. The general form of the switch statement is as shown below:

```
switch (expression)
{
    case value-1:
        block-1
        break;
    case value-2:
        block-2
        break;
    ......
    default:
        default-block;
        break;
}
statement-x;
```

The expression is an integer expression or characters. Value-1, value-2 .... are constants or constant expressions (evaluable to an integral constant) and are known as case labels. Each of these values should be unique within a switch statement. block-1, block-2 .... are statement lists and may contain zero or more statements. There is no need to put braces around these blocks. Note that case labels end with a colon (:).

When the switch is executed, the value of the expression is successively compared against the values value-1, value-2.... If a case is found whose value matches with the value of its expression, then the block of statements that follows the case are executed.

The break statement at the end of each block signals the end of a particular case and causes an exit from the switch statement, transferring the control to the statement-x following the switch.

The default is an optional case. When present, it will be executed if the value of the expression does not match with any of the case values. If not present, no action takes place if all matches fail and the control goes to the statement-x. (ANSI C permits the use of as many as 257 case labels).

The selection process of switch statement is illustrated in the flow chart shown Fig. 5.11.

![](img/acff8e5ea467309778ced9af87769659_72_0.png)

**Fig. 5.11 Selection process of the switch statement**

The switch statement can be used to grade the students as discussed in the last section. This is illustrated below:

```
index = marks/10;
switch (index)
{
    case 10:
    case 9:
        grade = "Honours";
        break;
    case 7:
    case 6:
        grade = "First Division";
        break;
    case 5:
        grade = "Second Division";
        break;
    case 4:
        grade = "Third Division";
        break;
    default:
        grade = "Fail";
        break;
}
printf("%s\n", grade);
```

Note that we have used a conversion statement where index is defined as an integer. The variable index takes the following integer value.

| Marks | Index |
|-------|-------|
| 100 | 10 |
| 90-99 | 9 |
| 80-89 | 8 |
| 70-79 | 7 |
| 60-69 | 6 |
| 50-59 | 5 |
| 40-49 | 4 |

This segment of the program illustrates two important features. First, it uses empty cases. The first three cases will execute the same statements grade = 'Honours'; Same is the case with case 7 and case 6. Second, default condition is used for all other cases where marks is less than 40. The switch statement is often used for menu selection. For example:

```
printf(" TRAVEL GUIDE\n\n");
printf(" A Air Timings\n");
printf(" T Train Timings\n");
printf(" B Bus Service\n");
printf(" A To Agra\n");
printf("Enter your choice:");
character = getchar();
switch (character)
{
case 'A' :
    air-display();
    break;
case 'B' :
    bus-display();
    break;
case 'T' :
    train-display();
    break;
default :
    printf(" No choice\n");
}
```

It is possible to nest the switch statements. That is, a switch may be part of a case statement. ANSI C permits 15 levels of nesting.

### Rules for switch statement

- The switch expression must be an integral type.
- Case labels must be constants or constant expressions.
- Case labels must be unique. No two labels can have the same value.
- Case labels must end with colon.
- The break statement transfers the control out of the switch statement.
- The break statement is optional. That is, two or more case labels may belong to the same statements.
- The default label is optional. If present, it will be executed when the expression does not find a matching case label.
- There can be at most one default label.
- The default may be placed anywhere but usually placed at the end.
- It is permitted to nest switch statements.

## 5.8 THE ?: OPERATOR

The C language has an unusual operator, useful for making two-way decisions. This operator is a combination of ? and :, and takes three operands. This operator is popularly known as the conditional operator. The general form of use of the conditional operator is as follows:

```
conditional expression ? expression1 : expression2
```

The conditional expression is evaluated first. If the result is nonzero, expression1 is evaluated and is returned as the value of the conditional expression. Otherwise, expression2 is evaluated and its value is returned. For example, the segment

```
if (x < 0)
    flag = 0;
else
    flag = 1;
```

can be written as flag = ( x < 0 ) ? 0 : 1;

Consider the evaluation of the following function:

```
y = 1.5x + 3 for x <= 2
y = 2x + 5 for x > 2
```

This can be evaluated using the conditional operator as follows:

```
y = ( x > 2 ) ? ( 2 * x + 5 ) : ( 1.5 * x + 3 );
```

The conditional operator may be nested for evaluating more complex assignment decisions.

For example, consider the weekly salary of a salesgirl who is selling some domestic products. If x is the number of products sold in a week, her weekly salary is given by

```
salary = 4x + 100 for x < 40
300 for x = 40
4.5x + 150 for x > 40
```

This complex equation can be written as

```
salary = ( x != 40 ) ? ( ( x < 40 ) ? ( 4*x+100 ) : ( 4.5*x + 150 ) ) : 300 ;
```

The same can be evaluated using if...else statements as follows:

```
if ( x < 40 )
    salary = 4 * x + 100;
else if ( x == 40 )
    salary = 300;
else
    salary = 4.5 * x + 150;
```

When the conditional operator is used, the code becomes more concise and perhaps, more efficient. However, the readability is poor. It is better to use if statements when more than single nesting of conditional operator is required.

## Example 5.6

An employee can apply for a loan at the beginning of every six month but he will be sanctioned the amount according to the following company rules:

- Rule 1: An employee cannot enjoy more than two loans at any point of time.
- Rule 2: Maximum permissible total loan is limited and depends upon category of the employee.

A program to process loan applications and to sanction loans is given Fig. 5.12.

```
#define MAXLOAN 50000
main()
{
long int loan1, loan2, loan3, sancloan, sum23;
printf("Enter the values of previous two loans:\n");
scanf("%d %d", &loan1, &loan2);
printf("\nEnter the value of new loan:\n");
scanf("%d", &loan3);
sum23 = loan2 + loan3;
sancloan = (loan1>0) ? 0 : ((sum23>MAXLOAN)?
    MAXLOAN - loan2 : loan3 );
printf("\n\n");
printf("Previous loans pending:%d\n%d\n",loan1,loan2);
printf("Loan requested = %d\n", loan3);
printf("Loan sanctioned = %d\n", sancloan);
}
```

Output
Enter the values of previous two loans:
0 20000
Enter the value of new loan:
45000
Previous loans pending:
0 20000
Loan requested = 45000
Loan sanctioned = 30000
Enter the values of previous two loans:
1000 15000
Enter the value of new loan:
25000
Previous loans pending:
1000 15000
Loan requested = 25000
Loan sanctioned = 0
```

**Fig. 5.12 Illustration of the conditional operator**

The program uses the following variables:
loan3 - present loan amount
loan2 - previous loan amount pending
loan1 - previous to previous loan pending
sum23 - sum of loan2 and loan3
sancloan - loan sanctioned

The rules for sanctioning new loan are:

- 1. loan1 should not be more than MAXLOAN.
- 2. loan2 + loan3 should not be more than MAXLOAN.

Note the use of long int type to declare variables.

## Some Guidelines for Writing Multiway Selection Statements

Complex multiway selection statements require special attention. The readers should be able to understand the logic easily. Given below are some guidelines that would help improve readability and facilitate maintenance.

- Avoid compound negative statements. Use positive statements wherever possible.
