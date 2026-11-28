7.36 Someone who has an adequate understanding of the problem. If you adequately understand the nature of the problem you are trying to solve, you can write a description of the problem domain yourself. If you do not thoroughly understand the nature of the problem, you should have an expert write the description for you.

7.37 Start by identifying all the nouns (including pronouns and noun phrases) in the problem domain description. Each of these is a potential class. Then, refine the list to include only the classes that are relevant to the problem.

7.38 It is often helpful to ask the questions “In the context of this problem, what must the class know? What must the class do?”

+   7.39 A) Begin by identifying the nouns: doctor, patients, practice, patient, procedure, description, fee, statement, office manager, name, address, and total charge. After eliminating duplicates, objects, and simple data items that can be stored in variables, the remaining list of potential classes is: Doctor, Practice, Patient, Procedure, Statement, and Office manager.
+   B) The necessary classes for this problem are: Patient, Procedure, and Statement.
+   C) The Patient class knows the patient’s name and address. The Procedure class knows the procedure description and fee. The Statement class knows each procedure that was performed. The Statement class can calculate total charges.

# Chapter 8

+   8.1 A) int empNum[100];
+   B) double payRate[25];
+   C) long miles[14];
+   D) string stateCapital[50];
+   E) double lightYears[1000];

```
8.2 int readings[-1]; // Size declarator cannot be negative
float measurements[4.5]; // Size declarator must be an integer
int size;
string name[size]; // Size declarator must be // a literal or named constant
```

8.3 0 through 3

+   8.4 A) 15
+   B) 6

8.5 Array bounds checking is a safeguard provided by some languages. It prevents a program from using a subscript that is beyond the boundaries of an array. C++ does not perform array bounds checking.

+   8.6 1
+   2
+   3
+   4
+   5