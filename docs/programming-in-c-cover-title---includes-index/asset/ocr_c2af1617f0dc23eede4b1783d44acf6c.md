# Answers to Multiple-choice Questions

61.d 62. d 63. c 64. a 65. b 66. a 67. b 68. c 69. c 70. a 71. a 72. b 73. c 74. c 75. d

# Programming Exercises

| Program | 1 Define a data type for storing complex numbers and implement addition, subtraction, multiplication, conjugate and modulus operations for the defined type |
|---|---|
| Line PE 9-1.c | Output window |
| 1 //Definition of complex data type and various operations applicable on it | Enter the real and imaginary part of first complex number: |
| 2 #include<stdio.h> | 2 3 |
| 3 #include<math.h> | Enter the real and imaginary part of second complex number: |
| 4 #include<string.h> | 4 5 |
| 5 #include<complex.h> | The result of addition is 6+8i |
| 6 { | The result of subtraction is -2-2i |
| 7 int re; | The result of multiplication is -7+14i |
| 8 int im; | The result of conjugate of nol is 2-3i |
| 9 }; | The result of modulus of nol is 3.605551 |
| 10 typedef struct complex COMP. | |
| 11 COMP add(COMP, COMP); | |
| 12 COMP sub(COMP, COMP); | |
| 13 COMP mult(COMP, COMP); | |
| 14 COMP conjugate(COMP); | |
| 15 COMP modulus(COMP); | |
| 16 float modulus(char*); | |
| 17 void print(char* opr, COMP result, char* ma="\0"); | |
| 18 void print(char* char, float); | |
| 19 main() | |
| 20 { | |
| 21 COMP no1, no2, result; | |
| 22 float mod; | |
| 23 printf("Enter the real and imaginary part of first complex number.\n"); | |
| 24 scanf("%f %d", &no1.re, &no1.im); | |
| 25 printf("Enter the real and imaginary part of second complex number.\n"); | |
| 26 scanf("%f %d", &no2.re, &no2.im); | |
| 27 result=add(no1, no2); | |
| 28 print("addition", result); | |
| 29 result=sub(no1, no2); | |
| 30 print("subtraction", result); | |
| 31 result=mult(no1, no2); | |
| 32 print("multiplication", result); | |
| 33 result=conjugate(no1); | |
| 34 print("conjugate", result, "no1"); | |
| 35 mod=modulus(no1); | |
| 36 print("mod", mod); | |
| 37 COMP ada(COMP no1, COMP no2) | |
| 38 { | |
| 39 COMP result; | |
| 40 result.re=no1.re+no2.re; | |
| 41 result.im=no1.im+no2.im; | |
| 42 return result; | |
| 43 } | |