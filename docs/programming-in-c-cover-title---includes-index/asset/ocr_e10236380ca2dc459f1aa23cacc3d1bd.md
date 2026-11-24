Within the body of the function fun, the expression a(2,3), calls the function pointed to by a with 2 and 3 as the arguments. Since at present points to the function add, the function add is called with the arguments 2 and 3. The value returned by the function add, i.e. 5 is returned by the function fun. Therefore, 5 gets printed. In the next print statement, the function fun is called with sub as the argument. The starting address of the function sub is passed as an argument to the parameter a of the function fun. The expression a(2,3), calls the function pointed to by a with 2 and 3 as the arguments. Since a now points to the function sub, the function sub is called with the arguments 2 and 3. The value returned by the function sub, i.e. -1 is returned by the function fun and is printed in the function main. Thus, the output.

65. Result of operation is 10 Result of operation2 is 3 Explanation:

f. returning_fps is a function that takes an integer and returns a pointer to a function that takes two integers and returns an integer. When the function f returning_fps is invoked with argument values i+= and j-=3, it returns pointers to the functions sub and div, respectively. The returned pointers are used to invoke the respective functions with argument values i5 and 5. The invoked functions sub and div return integer values 10 and 3, respectively. These returned values are assigned to the variables res1 and res2 and are printed by the print function.

# Answers to Multiple-choice Questions

+   66. b. 67. b. 68. b. 69. c. 70. b. 71. c. 72. b. 73. b 74. c 75. b 76. a. 77. c. 78. a 79. b 80. a. 81. b 82. a 83. d. 84. c. 85. a

# Programming Exercises

| Program 1 | Devise a C function that checks whether a given number is prime or not and illustrate its use |
| :--- | :--- |
| Line | PSE 5-1.c | Output window |
| 1 | //Function to check whether a given number is prime or not | Enter the number to be checked: 13 |
| 2 | #include<stdio.h>. | Number is prime |
| 3 | # int main(no). | Output window |
| 4 | main( | (second execution) |
| 5 | { | |
| 6 | int num; | Enter the number to be checked: 18 |
| 7 | printf("Enter the number to be checked: "); | Number is not prime |
| 8 | scanf("%d", &num); | |
| 9 | if(prime(num)==0) | |
| 10 | printf("Number is not prime \n"); | |
| 11 | else | |
| 12 | printf("Number is prime \n"); | |
| 13 | } | |
| 14 | int prime(int no) //Function definition | |
| 15 | { | |
| 16 | int i; | |
| 17 | for(i=2;i<=no;i++) | |
| 18 | if(no%i==0) //If number is divisible by any number from 2 to n-1 | |
| 19 | return 0; //If yes, number is not prime, return 0 | |
| 20 | return 1; //If no, number is prime, return 1 | |
| 21 | } | |