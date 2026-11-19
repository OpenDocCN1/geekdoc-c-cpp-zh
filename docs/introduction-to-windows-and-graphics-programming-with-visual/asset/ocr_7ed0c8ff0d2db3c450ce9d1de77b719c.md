# Table 1.6 Listing of AddMore.cpp

```
01 /*Calculation Example - Allows repeated summations*/
02 #include <stdio.h>
03 #include <conio.h>
04 void Addition (void);
05 void main (void)
06 {
07    char KeyStroak = 'y';
08    while (KeyStroak == 'y')
09    {
10       Addition();
11       printf ("\n\nAnother sum? (y or n) ");
12       KeyStroak = _getche();
13    }
14 }
15 void Addition (void)
16 {
17    float a,b,c;
18    printf ("\n\nEnter first number: ");
19    scanf ("%f",&a);
20    printf ("\nEnter second number: ");
21    scanf ("%f",&b);
22    c=a+b;
23    printf ("\nThe sum is: %8.2f", c);
24 }
```

AddMore.cpp, the function used for summing has been upgraded and is now called the Addition function. This function prompts for and accepts keyboard inputs, performs the summation, and then displays the result. By calling this function as needed, further additions can be performed when desired.

The Addition function is declared in line 04 without any input arguments and without a returned value. In the re-declaration and prototype of lines 15–24, it can be seen that the function is self-contained. Line 17 declares variables a, b and c. Lines 18–21 contain the prompts for input and use scanf_s to obtain the values of a and b from the keyboard. The addition of a and b then takes place to determine the sum as c which is printed to the screen with an appropriate label in line 23. The function main() manages the use of the Addition function. In main(), the character variable KeyStroak is declared and initialized as "y"