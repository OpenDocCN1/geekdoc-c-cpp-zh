# # C++ Quick Reference

# # if Statements
if (condition)
{
    statements;
}
if (condition)
{
    statements;
}
else
{
    statements;
}
if (condition1)
{
    statements;
}
else if (condition2)
{
    statements;
}
else
{
    statements;
}

# # switch Statements
switch (intExpression)
{
    case value1:
        statements;
        break;
    ...
    case valuen:
        statements;
        break;
    default:
        statements;
}

# # Array/Initializer
int list[10];
int list[] = {1, 2, 3, 4};
# Multidimensional Array/Initializer
int list[10][15];
int list[2][2] = {{1, 2}, {3, 4}};

# # Dynamic Memory Creation/Deletion
int* p1 = new int;
int* p2 = new int[10];
delete p1;
delete [] p2;

# # Loop Statements
while (condition)
{
    statements;
}
do
{
    statements;
} while (condition);
for (init; condition; adjustment)
{
    statements;
}

+   # Frequently Used functions
+   time(0) returns current time
+   rand(seed) sets a new seed for generating random numbers
+   rand() returns a random integer
+   pow(a, b) returns a^b
+   # Character Functions
+   isdigit(c) returns true if c is a digit.
+   isalpha(c) returns true if c is a letter.
+   isalnum(c) returns true if c is a letter or a digit.
+   islower(c) returns true if c is a lowercase letter.
+   isupper(c) returns true if c is an uppercase letter.
+   tolower(c) returns a lowercase for c.
+   toupper(c) returns an uppercase for c.
+   # C-String Functions
+   strlen returns string length
+   strcpy copies a string
+   strcat concatenate two strings
+   strcmp compares two strings
+   atoi converts a string to a long value
+   itoa converts an integer to a string
+   # The string Class Member Functions
+   append appends new contents to the string
+   insert inserts new contents to the string
+   at retrieves character from the string
+   [] string substring operator
+   length returns the length of the string.
+   substr returns a substring from the string