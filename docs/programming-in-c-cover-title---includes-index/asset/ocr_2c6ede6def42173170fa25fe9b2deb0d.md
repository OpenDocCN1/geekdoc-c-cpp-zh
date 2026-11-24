d. Behavior of equality operator on the objects of an enumeration type: The equality operator can be applied to check the equality of two objects of an enumeration type. The piece of code in Program 9-41 illustrates the use of an assignment operator and the equality operator on the objects of an enumeration type.

| Line | Prog 9-41.c | Output window |
| :--- | :--- | :--- |
| 1 | //Equality of enumeration objects | Both the switches are in ON state |
| 2 | #include<stdio.h> | Remarks: |
| 3 | enum SWITCH {off, on}; | • An integer can also be assigned to an enumeration type |
| 4 | main() | • When the enumeration objects are assigned with integers, the compiler will not check whether the assigned value is valid for such an enumeration or not. However, it will issue a warning message |
| 5 | { | • It is possible to equate the enumeration objects of the same enumeration type |
| 6 | enum SWITCH s1=s2, s2; | • It is even possible to equate the enumeration object with an integer constant or an integer variable |
| 7 | s2=on; // Assignment to an enumeration variable | |
| 8 | if(s1=s2) // Testing the equality of two enumeration variables | |
| 9 | printf("Both the switches are in ON state\n"); | |
| 10 | else | |
| 11 | printf("Switches are in different states\n"); | |
| 12 | } | |

Program 9-41 | A program that illustrates the use of the equality operator on the objects of an enumeration type

e. Other operators: All the operators that work on integer objects can be applied on the objects of an enumeration type and those that can be applied on integer constants can be applied on enumerators. The piece of code in Program 9-42 illustrates the use of logical operators on the objects of enumeration types.

| Line | Prog 9-42.c | Output window |
| :--- | :--- | :--- |
| 1 | //Enumerations and logical operators | Series configuration |
| 2 | #include<stdio.h> | Enter the configuration of the circuit: (Press 1 for series and 2 for parallel) 1 |
| 3 | enum COMBINATION {series=1, parallels=2}; | Enter the status of the switches: (Press 0 for OFF state and 1 for ON state) 1 1 |
| 4 | enum SWITCH {OFF, ON}; | The bulb will glow |
| 5 | main() | Parallel configuration |
| 6 | { | |
| 7 | enum COMBINATION ckt; | |
| 8 | enum SWITCH s1, s2; | Output window (second execution) |
| 9 | printf("Enter the configuration of the circuit:\n"); | Enter the configuration of the circuit: (Press 1 for series and 2 for parallel) 1 |
| 10 | printf("Press 1 for series and 2 for parallel\n"); | Enter the status of the switches: (Press 0 for OFF state and 1 for ON state) 1 0 |
| 11 | scanf("%d",&ckt); | Circuit is not complete, bulb will not glow |
| 12 | printf("Enter the status of the switches.\n"); | |
| 13 | printf("(Press 0 for OFF state and 1 for ON state)\n"); | |
| 14 | scanf("%d %d",&s1,&s2); | |
| 15 | if(ckt==series) | |
| 16 | { | |
| 17 | if(s1==ON && s2==ON) | |
| 18 | printf("The bulb will glow"); | |