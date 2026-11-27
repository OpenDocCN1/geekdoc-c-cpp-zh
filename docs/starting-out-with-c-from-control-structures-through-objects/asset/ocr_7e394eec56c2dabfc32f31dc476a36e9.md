```
33 FeetInches FeetInches::operator + (const FeetInches &right)
34 {
35 FeetInches temp;
36
37 temp.inches = inches + right.inches;
38 temp.feet = feet + right.feet;
39 temp.simplify();
40 return temp;
41 }
42
43 //***************************************************************
44 // Overloaded binary - operator. *
45 //***************************************************************
46
47 FeetInches FeetInches::operator - (const FeetInches &right)
48 {
49 FeetInches temp;
50
51 temp.inches = inches - right.inches;
52 temp.feet = feet - right.feet;
53 temp.simplify();
54 return temp;
55 }
```

The FeetInches class is designed to hold distances or measurements expressed in feet and inches. It consists of eight member functions:

+   - A constructor that allows the feet and inches members to be set. The default values for these members is zero.
+   - A setFeet function for storing a value in the feet member.
+   - A setInches function for storing a value in the inches member.
+   - A getFeet function for returning the value in the feet member.
+   - A getInches function for returning the value in the inches member.
+   - A simplify function for normalizing the values held in feet and inches. This function adjusts any set of values where the inches member is greater than 12 or less than 0.
+   - An operator + function that overloads the standard + math operator.
+   - An operator - function that overloads the standard - math operator.

> NOTE: The simplify function uses the standard library function abs() to get the absolute value of the inches member. The abs() function requires that cstdlib be included.

The overloaded + and - operators allow one FeetInches object to be added to or subtracted from another. For example, assume the length1 and length2 objects are defined and initialized as follows:

```
FeetInches length1(3, 5), length2(6, 3);
```