Table 2.8 (Continued)

| 19 | Total = Sum (Set1); |
| 20 | _getch(); |
| 21 | printf ("\n\nThis is the result of the summation."); |
| 22 | printf ("\n%8.2f\n", Total); |
| 23 | _getch(); |
| 24 | ] |
| 25 | double Sum(struct AddData Numbers) |
| 26 | { |
| 27 | double Result; |
| 28 | printf ("\n\nThese are the numbers added in the function \"Sum():"); |
| 29 | printf ("\n%8.2f %8.2f %8.2f ", Numbers.Add1, Numbers.Add2, |
| 30 | Numbers.Add3); |
| 31 | Result = Numbers.Add1 + Numbers.Add2 + Numbers.Add3; |
| 32 | return (Result); |
| 33 | } |

Line 08 declares the function Sum which is designed to add the set of three variables together. The input argument for Sum is shown as the structure type AddData and the returned variable from Sum, after a summation is performed, is of type double. We will discuss Sum shortly. Line 12 declares Set1 as the name of a structure of type AddData. Also notice that lines 13–15 set initial values for each of the three variables which are the structure members of Set1. The syntax used to address one of the variables in the structure is to use the name of the structure followed by a dot or period (referred to as the “member access operator”) and then the name of the structure member. Line 14, for example, is setting the Add2 variable in Set1 to two. Line 17 of the program above displays the initialized values of the Set1 variables. In the printf statement of line 17, each variable is referred to by the structure name followed by a period and then the name of the structure member. Line 19 passes Set1 on to the function Sum and the returned value becomes the Total, which is finally displayed in line 22.

Looking now at the function prototype of Sum, we see in line 25 that the AddData structure passed into Sum is given the local name Numbers. Lines 29 and 30 display Add1, Add2 and Add3 again by using the syntax: structure name, period, variable name. The summation is performed in line 31 and, of course, Result is returned in line 32. Figure 2.8 shows the display of the StructOne window after execution.