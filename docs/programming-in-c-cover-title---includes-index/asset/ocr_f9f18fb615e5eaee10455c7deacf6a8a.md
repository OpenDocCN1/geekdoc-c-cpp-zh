| 19 | else | Output window (third execution) |
| 20 | printf("Circuit is not complete, bulb will not glow"); | Enter the configuration of the circuit: |
| 21 | } | (Press 1 for series and 2 for parallel): |
| 22 | else | 2 |
| 23 | { | Enter the status of the switches: |
| 24 | if(s1==DN || s2==DN) | (Press 0 for OFF state and 1 for ON state) |
| 25 | printf("The bulb will glow"); | 1 0 |
| 26 | else | The bulb will glow |
| 27 | printf("Circuit is not complete, bulb will not glow"); | Output window (fourth execution) |
| 28 | } | Enter the configuration of the circuit: |
| 29 | } | (Press 1 for series and 2 for parallel): |
| | | 2 |
| | | Enter the status of the switches: |
| | | (Press 0 for OFF state and 1 for ON state) |
| | | 0 0 |
| | | Circuit is not complete, bulb will not glow |

Program 9-42 | A program that illustrates the use of logical operators on the objects of the enumeration type

f. Type conversions: The objects of the enumeration type can participate in the expressions and can be passed as arguments to functions. Whenever necessary, an enumeration type is automatically promoted to an arithmetic type. The piece of code in Program 9-43 illustrates this fact.

| Line | Prog 9-43.c | Output window |
| 1 | //... | The number of vertices in sl are 3 |
| 2 | #include<stdio.h> | The number of vertices in s2 are 4 |
| 3 | enum shapes(triangle=3,quadrilateral,pentagon, hexagon); | Total number of vertices in sl and s2 are 7 |
| 4 | main() | No. of vertices in s3 are twice the no. of vertices in sl |
| 5 | { | The number of vertices in s3 are 6 |
| 6 | enum shapes sl=triangle, s2=quadrilateral, s3; | Remarks: |
| 7 | printf("The number of vertices in sl are %d\n",sl); | • Whenever objects of an enumeration type participate in an expression, they are promoted to arithmetic type, if required |
| 8 | printf("The number of vertices in s2 are %d\n",s2); | • In line number 11, the enumeration type enum shapes is initially promoted to an integer type and then later demoted back to the enumeration type enum shapes |
| 9 | printf("Total number of vertices in sl and s2 are %d\n",sl+s2); | |
| 10 | printf("\nNo. of vertices in s3 are twice the no. of vertices in sl\n"); | |
| 11 | s3=2*sl; | |
| 12 | | |
| 13 | printf("The number of vertices in s3 are %d\n",s3); | |
| | } | |

Program 9-43 | A program that illustrates the implicit-type conversion of an enumeration object