a is declared as unsigned. Therefore, the 16th bit is not considered as a sign bit but it is considered as a magnitude bit. Therefore, the value of a that gets printed is 65535. If one is added to a, carry overflows and the result turns out to be 0.

69. 43333
Explanation:
In v= m(u+0.5), first 2.5+0.5 is evaluated and turns out to be 4.0. This is then type casted to the integer and becomes 4.4 is then assigned to v. In w= m(u+0.5), first u is type casted to the integer, i.e. it becomes 3. Then 0.5 is added to make it 3.5. This value is then assigned to an integer variable. Before assignment, demotion will be carried out. 3.5 will be demoted to 3 and then assigned to w. In x= m((int)(u+0.5)), x will get a value 3. Instead of implicitly demoting 3.5 to 3 as in the previous case, it is now explicitly type casted to 3. In y= m((int)u), first 0.5 is type casted to 0. 0 is added to 3.5 and it comes out to be 3.5. 3.5 after implicit demotion is assigned to an integer variable y. Hence, the value assigned to y will be 3.

> Type casting can be done explicitly by using a type cast operator. The syntax of using a type cast operator is (target-type-name) expression.

70. 33333
Explanation:
The identifier u is declared as int. Therefore, 3.5 will be demoted to 3 and will then be assigned to u. Hence, u will have the value 3 instead of 3.5. All the remaining computations are carried out in the same way as in the previous answer.

# Answers to Multiple-choice Questions

+   71. a. 72. c. 73. a. 74. d. 75. a. 76. b. 77. b. 78. a. 79. b. 80. a. 81. c. 82. c. 83. b. 84. b. 85. a

# Programming Exercises

| Program 1 | Find one's and two's complement of a number |
| :--- | :--- |
| **Algorithm:** | |
| Step 1: Start | |
| Step 2: Read the number (num) | |
| Step 3: One's complement (oc) = ~num i.e. negate every bit using bitwise NOT operator | |
| Step 4: Two's complement (tc) = oc+1 i.e. two's complement is one's complement plus 1 | |
| Step 5: Print values of oc and tc | |
| Step 6: Stop | |
| Line | P2-1.c | Memory content | Output window |
| 1 | /* One's and two's complement | num=2 | Enter number: 2 |
| 2 | #include<stdio.h> | | One's complement is -3 |
| 3 | main() | B B B B B B B B B B B B B B B B | Two's complement is -2 |
| 4 | { | 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 | Remarks: |
| 5 | int num, oc, tc; | 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 | - It is bitwise NOT operator. |
| 6 | printf("Enter number: "); | | - The sign bits of oc and tc are 1. Hence, they are negative and are stored in two's-complement representation |
| 7 | scanf("%d",&num); | oc = -3 (Two's complement representation) | |
| 8 | oc = ~num; | | |
| 9 | tc = -oc; | 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 | |
| 10 | tc = tc; | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 | |
| | printf("One's complement is %d\n",oc); | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 | |