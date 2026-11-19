
## Table 2.8 (Continued)

```c
19 Total = Sum (Set1);
20 _getch();
21 printf ("\n\nThis is the result of the summation.");
22 printf ("\n%8.2f\n", Total);
23 _getch();
24 }
25 double Sum(struct AddData Numbers)
26 {
27 double Result;
28 printf ("\n\nThese are the numbers added in the function \"Sum():");
29 printf ("\n%8.2f %8.2f %8.2f ", Numbers.Add1, Numbers.Add2,
30 Numbers.Add3);
31 Result = Numbers.Add1 + Numbers.Add2 + Numbers.Add3;
32 return (Result);
33 }
```

Line 08 declares the function Sum which is designed to add the set of three variables together. The input argument for Sum is shown as the structure type AddData and the returned variable from Sum, after a summation is performed, is of type double. We will discuss Sum shortly. Line 12 declares Set1 as the name of a structure of type AddData. Also notice that lines 13–15 set initial values for each of the three variables which are the structure members of Set1. The syntax used to address one of the variables in the structure is to use the name of the structure followed by a dot or period (referred to as the “member access operator”) and then the name of the structure member. Line 14, for example, is setting the Add2 variable in Set1 to two. Line 17 of the program above displays the initialized values of the Set1 variables. In the printf statement of line 17, each variable is referred to by the structure name followed by a period and then the name of the structure member. Line 19 passes Set1 on to the function Sum and the returned value becomes the Total, which is finally displayed in line 22.

Looking now at the function prototype of Sum, we see in line 25 that the AddData structure passed into Sum is given the local name Numbers. Lines 29 and 30 display Add1, Add2 and Add3 again by using the syntax: structure name, period, variable name. The summation is performed in line 31 and, of course, Result is returned in line 32. Figure 2.8 shows the display of the StructOne window after execution.

![](img/38091df2d0fa8b61e4b8117934be7c84_82_0.png)

Figure 2.8 Display Window for StructOne

## 2.5.2 Further exploring the structure AddData

The StructOne example in the previous section introduced the data structure concept and used a simple structure called AddData to carry out a summation operation. This section continues the theme and works with the StructTwo project available in the folder Chap29_StructTwo. The StructTwo.cpp file is shown in Table 2.9. It begins again by declaring the structure of type AddData in lines 04–07. In line 08 we see the new declaration of the function Sum. Here we take advantage of the C++ capability to reference a data structure without using the “struct” prefix once the structure has been declared.

The input argument for Sum in line 08 now appears only as “AddData”. Also, in main() at line 12 Set1 and Set2 are declared as structures of type AddData. As in line 08, we are again able to dispense with the struct prefix in this statement. Lines 13–21 initialize Set1, carry out the summation and display the result. Line 23 takes advantage of the ability to equate two data structures of the same type. In this case, the individual Set2 variables are all set equal to their corresponding Set1 values by line 23. Afterward, the Set2 values can still be addressed and manipulated separately as we see in lines 24–26 where each of the values is multiplied by two. The Set2 variables are displayed in line 28.

## Table 2.9 (Continued)

```c
01 /*A Second Example with the Structure AddData*/
02 #include <stdio.h>
03 #include <conio.h>
04 struct AddData
05 {
06     double Add1, Add2, Add3;
07 };
08 double Sum(AddData);
09 void main(void)
10 {
11     double Total;
12     AddData Set1, Set2;
13     Set1.Add1 = 1.;
14     Set1.Add2 = 2.;
15     Set1.Add3 = 3.;
16     printf("This is the first set of numbers initialized in \"main\"):";
17	printf ("\n%8.2f %8.2f %8.2f", Set1.Add1, Set1.Add2, Set1.Add3);
18	_getch();
19	Total = Sum (Set1);
20	printf ("\n\nThis is the result of the first summation:");
21	printf ("\n%8.2f\n", Total);
22	_getch();
23	Set2 = Set1;
24	Set2.Add1 *= 2;
25	Set2.Add2 *= 2;
26	Set2.Add3 *= 2;
27	printf ("\n\nThese are the Set2 numbers from \'main\'");
28	printf ("\n%8.2f %8.2f %8.2f", Set2.Add1, Set2.Add2, Set2.Add3);
29	_getch();
30	Total = Sum (Set2);
31	printf ("\n\nThis is the result of the Set2 summation:");
32	printf ("\n%8.2f\n", Total);
33	_getch();
34	}
35	double Sum(AddData Numbers)
36	{
37	double Result;
38	Result = Numbers.Add1 + Numbers.Add2 + Numbers.Add3;
39	return(Result);
40	}
```

A summation is performed by passing Set2 on to the function Sum in line 30 and then the Total is displayed by line 32. The resulting final display is shown in Figure 2.9.

![](img/38091df2d0fa8b61e4b8117934be7c84_84_0.png)

Figure 2.9 Final Display from StructTwo

## 2.5.3 Pointing to a structure

Pointers can be used to represent the memory locations of structures in much the same way as they are used for variables and arrays. Once a pointer has been defined for a particular structure, each variable which is a structure member can be addressed by using the pointer name in conjunction with the variable name. This is illustrated in the listing of StructPointer.cpp in Table 2.10 from the folder Chap2N10_StructPointer. The first indication of the use of a pointer in this listing is at line 08 where the function Sum is declared with the argument AddData*. This means that, in its revised form, Sum is expecting to receive a pointer input providing the address of the particular AddData structure on which it should operate. At line 12 in main(), the AddData structure Set1 is declared and the AddData pointer PtrSet1 is declared on line 13. Line 14 assigns PtrSet1 to represent the memory location of Set1 (denoted as &Set1).

Lines 15–19 assign values to the variables of Set1 and display them. Line 21 passes the pointer PtrSet1 into the function Sum to give access to Set1 (incidentally, the notation &Set1 could have been used directly in calling Sum since &Set1 can also serve as a pointer). Looking now at the Sum prototype in lines 27–35, we can see in the re-declaration of line 27 that the pointer argument received by the function is given the name aPointer to be used within the function. Each of the variables within the data structure can be addressed by using an expression with the name of the pointer and an “arrow” (formed by a minus sign and a greater than sign) followed by the name of the variable of interest. For example, aPointer->Add1 refers to the first variable of the structure. This notation used directly in lines 31 and 32 where the variable values are displayed and in line 33 where the summation takes place. It should also be mentioned that the form *aPointer.Add1 would be an equivalent use of the pointer format that is seen less commonly than the arrow format. After returning from the Sum function, the program concludes by displaying the summation result in line 24. The output displayed by StructPointer is shown in Figure 2.10.

## Table 2.10 Listing of StructPointer.cpp

```c
01 /*Using a Pointer to Refer to a Structure*/
02 #include <stdio.h>
03 #include <conio.h>
04 struct AddData
05 {
06 double Add1, Add2, Add3;
07 };
08 double Sum(AddData*);
09 void main(void)
10 {
11 double Total;
12 AddData Set1;
13 AddData *PtrSet1;
14 PtrSet1 = &Set1;
15 Set1.Add1 = 2.;
16 Set1.Add2 = 4.;
17 Set1.Add3 = 6.;
18 printf ("These are the numbers initialized in \"main\":");
19 printf ("%8.2f %8.2f %8.2f", Set1.Add1, Set1.Add2, Set1.Add3);
20 getch();
21 Total = Sum (PtrSet1);
22 getch();
23 printf ("\n\nThis is the result of the summation.");
24 printf ("%8.2f\n", Total);
25 getch();
26 }
27 double Sum(AddData* aPointer)
28 {
29 double Result;
30 printf ("\n\nThese are accessed by pointer in the function \"Sum\":");
31 printf ("%8.2f %8.2f %8.2f ", aPointer->Add1, aPointer->Add2,
32 aPointer->Add3);
33 Result = aPointer->Add1 + aPointer->Add2 + aPointer->Add3;
34 return(Result);
35 }
```

![](img/38091df2d0fa8b61e4b8117934be7c84_86_0.png)

Figure 2.10 StructPointer Results

## 2.5.4 An array of structures

The use of the data structure concept can be extended to develop arrays of data structures. This means that once a structure type has been established (as for “AddData” in the previous sections) it is possible to declare an array corresponding to a particular structure type. The example StructArray can be found in the folder Chap211_StructArray.
