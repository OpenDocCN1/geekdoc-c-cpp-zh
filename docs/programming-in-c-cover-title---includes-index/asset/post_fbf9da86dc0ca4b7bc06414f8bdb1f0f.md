

| 15 | printf("This is a statement after return statement\n"); | This is depicted by trace arrows 6 and 7 |
| :--- | :--- | :--- |
| 16 | printf("Unreachable code\n"); | The execution of the function printsum is terminated and the main function resumes its execution |
| 17 | } | printf statements in line numbers 15 and 16 remain unreachable |

### Program 5-4: A program that illustrates the use of return statement inside void function

2. A void function call expression evaluates to void. Hence, such expressions cannot be placed on the right side of an assignment operator. For example, the expression a=printsum() is erroneous if printsum is a void function. The code snippet in Program 5-5 illustrates this fact.

| Line | Prog 5-5.c | Output window |
| :--- | :--- | :--- |
| 1 | //void function call expression cannot be assigned to a variable | Compilation error "Not an allowed type in function main" |
| 2 | #include<stdio.h> | |
| 3 | void printsum(void); | Remarks: |
| 4 | void main(void) | The return type of the function printsum is void |
| 5 | { | An expression of type void cannot be assigned to a variable |
| 6 | int a; | Hence, the expression a=printsum() in line number 7 is erroneous |
| 7 | a=printsum(); | |
| 8 | printf("The value of a is %d",a); | |
| 9 | } | |
| 10 | void printsum(void) | |
| 11 | { | |
| 12 | printf("Sum of 2 and 3 is %d",2+3); | |
| 13 | } | |

### Program 5-5: A program that illustrates the void function call expression, which cannot be assigned to a variable

Also, the keyword void is sometimes placed within parentheses in the function header to signify that the function does not have any input. This is depicted in the code snippet in Program 5-5.

## 5.3.1.1.3.2 Function with Inputs and No Output

The function printsum developed in Program 5-2 is rigid. Each invocation of the function printsum prints the sum of 2 and 3. It cannot be used to print the sum of different values. The reason behind this rigidity of the printsum function is the lack of inputs to it. A function can be made flexible by adding inputs to it. The modified flexible form of the code listed in Program 5-2 is mentioned in Program 5-6.

The observable points about the code snippet given in Program 5-6 are as follows:

- 1. The printsum function developed in Program 5-6 is flexible as compared to the printsum function developed in Program 5-2. It can now be used to print the sum of any two integer values.
- 2. This flexibility is due to the added inputs. The printsum function now accepts two inputs of the integer type.

| Trace | Prog 5-6.c | (Column 4) | Output window |
| :--- | :--- | :--- | :--- |
| 1 | //Function with inputs and no output | | Enter values of a & b 4 6 |
| 2 | #include <stdlib.h> | | Sum 4 and 6 is 10 |
| 3 | #include stdlib.h | | Enter values of a & b again 7 2 |
| 4 | void printsum(int in); | main { actual arguments printsum(a,b); } | Sum 7 and 2 is 9 |
| 5 | //Function definitions | | Remarks: |
| 6 | void main() | formal parameters printsum(int x, int y) { ... } | • Function printsum accepts two |
| 7 | { | | arguments, i.e. inputs |
| 8 | int a,b; | | • In line number 11, a and b are |
| 9 | printf("Enter values of a & b\n"); | | known as actual arguments |
| 10 | scanf("%d %d",&a,&b); | | • In line number 16, x and y are |
| 11 | printsum(a,b); | | known as formal parameters |
| 12 | printf("Enter values of a & b again\n"); | | • The parameters declared in |
| 13 | scanf("%d %d",&a,&b); | | the function header are like |
| 14 | printsum(a,b); | | other local variables declared |
| 15 | } | | inside the body of a function |
| 16 | void printsum(int x, int y) | | • After execution of the function |
| 17 | { | | call in line number 11, |
| 18 | printf("Sum of %d and %d is %d\n",x,y); | | the values of a and b are copied |
| 19 | } | | into the variables x and y |
| | | | and the control is transferred |
| | | | to the function |

### Program 5-6: A program that uses a function with inputs

3. A function with inputs can be called in a similar way as a function without input is called, i.e. by using a function call operator. Inputs to a function are given by providing comma-separated expressions within the parentheses of the function call operator. For example, the printsum function defined in Program 5-6 can be called in the following ways:
printsum(2,3); //Inputs are constants 2 and 3
printsum(a,b); //Inputs are variables a and b
printsum(a+2,b-3); //Inputs are expressions a+2 and b-3

4. The expressions that appear within the parentheses of a function call are known as actual arguments, and the variables declared in the parameter list in the function header are known as formal parameters. For example, in Program 5-6, a and b are actual arguments of printsum function and x and y are the formal parameters.

5. The comma separating the actual arguments in a function call are not comma operators. If commas separating arguments in a function call are considered to be comma operators, then no function could have more than one argument. The commas appearing between the arguments in a function call are just separators.

- 6. The below-mentioned steps are followed when a function with inputs is invoked:
  - a. The actual argument expressions are evaluated.
  - b. The program control is transferred to the called function and the result of the evaluation of the actual argument expressions are assigned to the formal parameters on one-to-one basis as shown in column 4 of Program 5-6.
  - c. The execution of the calling function is suspended and the called function starts the execution.

7. When the execution of the called function (with no output) is complete, the program control returns to the calling function, and the calling function resumes its execution.

Consider the code snippet in Program 5-7, which has a more generalized form of printsum function defined in Program 5-6. The developed printsum function can now print the output in decimal, octal or hexadecimal number system according to the user's requirement.

| Line | Prog 5-7.c | Output window |
| :--- | :--- | :--- |
| 1 | //Further generalization of printsum | Enter the values of a & b 2 10 |
| 2 | #include<stdio.h> | Enter base of output(D,O or H) H |
| 3 | //Function printsum accepts three inputs | Sum of 2 and 10 in hexadecimal is C |
| 4 | void printsum(int, int, char); | Remarks: |
| 5 | /*Function definition | • The flexibility of the function printsum is |
| 6 | void main() | increased by providing an additional |
| 7 | { | input, i.e. base |
| 8 | int a,b; | • If flushall() function is not used before the |
| 9 | char base; | use of the scanf function, the scanf function might not prompt the user to enter |
| 10 | printf("Enter the values of a & b \n"); | a character |
| 11 | scanf("%d %d",&a,&b); | • The function flushall is used to flush, i.e. |
| 12 | printf("Enter base of output(D,O or H)\n"); | empty the streams so that the scanf |
| 13 | flushall(); | function prompts the user to enter a |
| 14 | scanf("%c",&base); | character |
| 15 | printsum(a,b,base); | |
| 16 | } | |
| 17 | void printsum(int x, int y, char base) | |
| 18 | { | |
| 19 | if(base=='d'||base=='D') | |
| 20 | printf("Sum of %d and %d in decimal is %d",x,x+y); | |
| 21 | else if(base=='o'||base=='O') | |
| 22 | printf("Sum of %d and %d in octal is %o",x,x+y); | |
| 23 | else if(base=='h'||base=='H') | |
| 24 | printf("Sum of %d and %d in hexadecimal is %X",x,x+y); | |
| 25 | } | |

### Program 5-7: A program that uses a more generalized form of the printsum function developed in Program 5-6

Forward Reference: flushall() and streams (refer Question number 15 and its answer, Chapter 6).

## 5.3.1.1.3.3 Function with Inputs and One Output

The function printsum developed in Programs 5-6 and 5-7 receives inputs but does not return any value, rather it prints the result of the computation. However, the printing of the result of the computation by the called function is not always desired. The result of the computation
