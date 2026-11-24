| Line | PE 2-1.c | Memory content | Output window |
|---|---|---|---|
| 11 | printf("Two's complement is %d\n",it); | it = -2 (Two's complement representation) | |
| 12 | } | B B B B B B B B B B B B B B B B\n16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1\n1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 | |

# Program 2 | Assuming that bit numbering starts from 1. Write a C program to set a particular bit in a given number

+   - Step 1: Start
+   - Step 2: Read the number (num)
+   - Step 3: Read the bit number (bit) that is to be set (i.e. to be made 1) in the given number
+   - Step 4: Construct a temporary number such that it has 1 at the bit position that is to be set in the given number and zero elsewhere. Temporary number can be constructed by using left-shift operator as temp=1<<(bit-1)
+   - Step 5: To set the bit in the given number, perform bitwise OR of the number with the constructed temporary number and save it in the number i.e. num=num|temp
+   - Step 6: Print number (num)
+   - Step 7: Stop

| Line | PE 2-2.c | Memory content | Output window |
|---|---|---|---|
| 1 | //Set particular bit in a given number | | Enter number 5 |
| 2 | #include<stdio.h> | | Enter the bit number to be set 2 |
| 3 | main() | num=5 | Value after setting bit is 7 |
| 4 | { | B B B B B B B B B B B B B B B B\n16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1\n0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 1 | |
| 5 | int num, bit, temp; | | |
| 6 | printf("Enter number\n"); | | |
| 7 | scanf("%d",&num); | | |
| 8 | printf("Enter the bit number to be set\n"); | After setting bit 2, the value of num becomes | |
| 9 | scanf("%d",&bit); | | |
| 10 | temp=1<<(bit-1); | B B B B B B B B B B B B B B B B\n16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1\n0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 | |
| 11 | num=num|temp; | | |
| 12 | printf("Value after setting bit is %d\n", num); | i.e. 7 | |
| 13 | } | | |

# Program 3 | Assuming that bit numbering starts from 1. Write a C program to negate a particular bit in a given number

+   - Step 1: Start
+   - Step 2: Read the number (num)
+   - Step 3: Read the bit number (bit) that is to be negated (i.e. to be made 1 if it is 0 and vice-versa) in the given number
+   - Step 4: Construct a temporary number such that it has 1 at the bit position that is to be negated and zero elsewhere. Temporary number can be constructed by using left-shiftoperator as temp=1<<(bit-1)
+   - Step 5: To negate the bit in the given number, perform bitwise XOR of the number with the constructed temporary number and save result in the number i.e. num=num^temp
+   - Step 6: Print number (num)
+   - Step 7: Stop