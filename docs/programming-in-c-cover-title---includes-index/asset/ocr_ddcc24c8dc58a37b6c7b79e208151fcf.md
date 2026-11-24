100. Consider the following fragment of C code. How many times will the following loop be executed?
x=500;
while(x<=500)
{
x=x-600;
if(x!=0) break;
}
)
a. 0		c. 500
b. 100		d. 1

# Outputs and Explanations to Code Snippets

**36. Compilation error**
**Explanation:**
Non-executable statements can be placed outside the body of a function but executable statements can only be placed within the body of a function. c=a+b; is an executable statement and cannot be placed outside the body of a main function. To remove this error, place the statement c=a+b; inside the body of the main function.

**37. Compilation error (Statement missing : in function main)**
**Explanation:**
c=a+2*b is not a statement. It is an expression. No entity smaller than a statement can independently exist in a C program. Hence, the error. To remove this error, convert the expression c=a+2*b into a statement by terminating it with a semicolon.

**38. a and b are not equal**
**Explanation:**
printf("a and b are not equal"), does not belongs to if body. It is a statement next to if statement and will always be executed irrespective of the result of evaluation of if controlling expression.

**39. No output**
**Explanation:**
The if body is a compound statement consisting of two printf statements. Being a compound statement, it will be treated as a unit, i.e. a single statement. Either all of its constituent statements will be executed or none will get executed depending upon the outcome of the if controlling expression. Here, if the controlling expression evaluates to false. Hence, if body (i.e. printf statements) will not be executed and thus, there is no output.

**40. a and b are equal**
**Explanation:**
The controlling operator of if-else statement is a=b. An assignment operator has been used instead of equality operator. The value of b is assigned to a and the value of expression comes out to be 20 (i.e. the assigned value of b). 20 is a non-zero value, i.e. true. If the if-else controlling expression evaluates to true, if body will get executed. Hence, if body (i.e. printf("a and b are equal")) gets executed and a and b are equal as the result.

**41. Compilation error (Misplaced else in function main)**
**Explanation:**
This error is due to the presence of a semicolon after the if-else controlling expression. The mentioned code will be interpreted in the following way: