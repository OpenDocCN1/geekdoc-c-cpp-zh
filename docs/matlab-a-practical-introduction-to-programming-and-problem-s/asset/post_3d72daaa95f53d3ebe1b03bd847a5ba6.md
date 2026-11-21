
>> x = 1.1;
>> y = calc(x)
y =
   1.2100

## QUICK QUESTION!

How could you write a function to determine whether an input argument is a scalar, vector, or matrix?

Answer: To do this, the size function can be used to find the dimensions of the input argument. If both the number of rows and columns is equal to 1, then the input argument is a scalar. If, on the other hand, only one dimension is 1, the input argument is a vector (either a row or column vector). If neither dimension is 1, the input argument is a matrix. These three options can be tested using a nested if-else statement. In this example, the word 'scalar', 'vector', or 'matrix' is returned from the function.

```
findargtype.m
function outtype = findargtype(inputarg)
% findargtype determines whether the input
% argument is a scalar, vector, or matrix
% Format of call: findargtype(inputArgument)
% Returns a string

[r c] = size(inputarg);
if r == 1 && c == 1
    outtype = 'scalar';
elseif r == 1 || c == 1
    outtype = 'vector';
else
    outtype = 'matrix';
end
end
```

Examples of calling this function are:

```
>> findargtype(33)
ans =
scalar
```

```
>> findargtype([2:5])
ans =
vector
```

```
>> findargtype(zeros(2,3))
ans =
matrix
```

> Note: There is no need to check for the last case: If the input argument isn't a scalar or a vector, it must be a matrix!

### PRACTICE 3.4

Modify the function findargtype to return 'scalar', 'row vector', 'column vector', or 'matrix' depending on the input argument.

Another example demonstrates choosing from more than just a few options. The following function receives an integer quiz grade, which should be in the range from 0 to 10. The function then returns a corresponding letter grade, according to the following scheme: a 9 or 10 is an 'A', 8 is a 'B', 7 is a 'C', a 6 is a 'D', and anything that is an 'F'. Since the possibilities are mutually exclusive, we could implement the grading scheme using separate if statements. However, it is more efficient to have one if-else statement with multiple elseif clauses. Also, the function returns the value 'X' if the quiz grade is not valid. The function assumes that the input is an integer.

```
letgrade.m
function grade = letgrade (quiz)
% letgrade returns the letter grade corresponding
% to the integer quiz grade argument
% Format of call: letgrade (integerquiz)
% Returns a character

% First, error-check
if quiz < 0 || quiz > 10
    grade = 'X';
end

% If here, it is valid so figure out the
% corresponding letter grade
elseif quiz == 9 || quiz == 10
    grade = 'A';
elseif quiz == 8
    grade = 'B';
elseif quiz == 7
    grade = 'C';
elseif quiz == 6
    grade = 'D';
else
    grade = 'F';
end
end
```

Three examples of calling this function are:

```
>> quiz = 8;
>> lettergrade = letgrade (quiz)
lettergrade =
B

>> quiz = 4;
>> letgrade (quiz)
ans =
F

>> lg = letgrade(22)
lg =
X
```

In the part of this if statement that chooses the appropriate letter grade to return, all of the logical expressions are testing the value of the variable quiz to see if it is equal to several possible values, in sequence (first 9 or 10, then 8, then 7, etc.). This part can be replaced by a switch statement.

## 3.5 THE SWITCH STATEMENT

A switch statement can often be used in place of a nested if-else or an if statement with many elseif clauses. Switch statements are used when an expression is tested to see whether it is equal to one of several possible values.

The general form of the switch statement is:

```
switch switch_expression
   case caseexp1
      action1
   case caseexp2
      action2
   case caseexp3
      action3
   % etc: there can be many of these
   otherwise
      actionn
end
```

The switch statement starts with the reserved word switch, and ends with the reserved word end. The switch_expression is compared, in sequence, to the case expressions (caseexp1, caseexp2, etc.). If the value of the switch_expression matches caseexp1, for example, then action1 is executed and the switch statement ends. If the value matches caseexp3, then action3 is executed, and in general if the value matches caseexp where i can be any integer from 1 to n, then the actioni is executed. If the value of the switch_expression does not match any of the case expressions, the action after the word otherwise is executed (the nth action, actionn).

For the previous example, the switch statement can be used as follows:

```
switchletgrade.m
function grade = switchletgrade(quiz)
% switchletgrade returns the letter grade corresponding
% to the integer quiz grade argument using switch
% Format of call: switchletgrade(integerQuiz)
% Returns a character
```

Note It is assumed that the user will enter an integer value. If the user does not, an error message will be printed or an incorrect result will be returned. Methods for remedying this are discussed in Chapter 4.

```
% First, error-check
if quiz < 0 || quiz > 10
    grade = 'X';
else
    % If here, it is valid so figure out the
    % corresponding letter grade using a switch
    switch quiz
        case 10
            grade = 'A';
        case 9
            grade = 'A';
        case 8
            grade = 'B';
        case 7
            grade = 'C';
        case 6
            grade = 'D';
        otherwise
            grade = 'F';
    end
end
end
```

Here are two examples of calling this function:

```
>> quiz = 22;
>> lg = switchletgrade(quiz)
lg =
X
>> switchletgrade(9)
ans =
A
```

Since the same action of printing 'A' is desired for more than one grade, these can be combined as follows:

```
switch quiz
    case {10, 9}
        grade = 'A';
    case 8
        grade = 'B';
    % etc.
```

The curly braces around the case expressions 10 and 9 are necessary.

In this example, we error-checked first using an if-else statement. Then if the grade was in the valid range, a switch statement was used to find the corresponding letter grade.

Sometimes the **otherwise** clause is used for the error message. For example, if the user is supposed to enter only a 1, 3, or 5, the script might be organized as follows:

```
switcherror.m
% Example of otherwise for error message
choice = input('Enter a 1, 3, or 5: ');
switch choice
    case 1
        disp('It's a one!!!')
    case 3
        disp('It's a three!!!')
    case 5
        disp('It's a five!!!')
    otherwise
        disp('Follow directions next time!!!')
end
```

In this example, actions are taken if the user correctly enters one of the valid options. If the user does not, the **otherwise** clause handles printing an error message. Note the use of two single quotes within the string to print a single quote.

```
>> switcherror
Enter a 1, 3, or 5: 4
Follow directions next time!!!
```

## 3.6 THE MENU FUNCTION

MATLAB has a built-in function called **menu** that will display a Figure Window with pushbuttons for the options. The first string passed to the menu function is the heading (an instruction), and the rest are labels that appear on the pushbuttons. The function returns the number of the button that is pushed. For example,

```
>> mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
```

will display the Figure Window seen in Figure 3.1 and store the result of the user's button push in the variable **mypick**.

![](img/bc8d48fdf2085fada03ec857f02d9145_113_0.png)

**FIGURE 3.1** Menu in Figure Window

There are three buttons, the equivalent values of which are 1, 2, and 3. For example, if the user pushes the “Sausage” button, **mypick** would have the value 3:

```
>> mypick
mypick =
     3
```

Note that the strings ‘Cheese’, ‘Shroom’, and ‘Sausage’ are just labels on the buttons. The actual value of the button push in this example would be 1, 2, or 3.

A script that uses this menu function would then use either an if-else statement or a switch statement to take an appropriate action based on the button pushed. For example, the following script simply prints which pizza to order, using a switch statement.

```
pickpizza.m
%This script asks the user for a type of pizza
% and prints which type to order using a switch
mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
switch mypick
  case 1
    disp('Order a cheese pizza')
  case 2
    disp('Order a mushroom pizza')
  case 3
    disp('Order a sausage pizza')
  otherwise
    disp('No pizza for us today')
end
```

This is an example of running this script and clicking on the “Sausage” button:

```
>> pickpizza
Order a sausage pizza
```

## QUICK QUESTION!

How could the otherwise action get executed in this switch statement? Answer: If the user clicks on the red “X” on the top right of the menu box instead of on one of the three buttons, the value returned from the menu function will be 0, which will cause the otherwise clause to be executed. This could also have been accomplished using a case 0 label instead of otherwise

Instead of using a switch statement in this script, an alternative method would be to use an if-else statement with elseif clauses.

```
pickpizzaelseif.m
%This script asks the user for a type of pizza
% and prints which type to order using if-else
mypick = menu('Pick a pizza', 'Cheese', 'Shroom', 'Sausage');
if mypick == 1
  disp('Order a cheese pizza')
```
