```
int main()
{
 .
 .
 .
 C();
 B();
 A();
 return 0;
}

void A()
{
 .
 .
 .
}

void B()
{
 .
 .
 .
}

void C()
{
 .
 .
 .
}
```

![](bbox=[0.68, 0.05, 0.9, 0.2])

FIGURE 8.2 Physical Versus Logical Order of Functions

# Function Parameters

Looking at the Welcome program, you can see that Print2Lines and Print4Lines are very similar functions. They differ only in the number of lines that they print. Do we really need two different functions in this program? Maybe we should write just one function that prints any number of lines, where the "any number of lines" is passed as an argument by the caller (main). Deciding to use only one function changes the design.

+   Main Level 0
+   Print lines (2)
+   Print "Welcome Home!"
+   Print lines (4)

+   Print Lines (in numLines) Level 1
+   FOR count going from 1 to numLines
+   Print "****************"

Here is a second version of the program, which uses just one function to do the printing. We call it NewWelcome.