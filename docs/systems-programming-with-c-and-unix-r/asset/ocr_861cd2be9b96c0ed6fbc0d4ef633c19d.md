output should be one contiguous string, printed on one line. Example: “Input: apple” should print “aelpp”.

# 9. What is the output of the following code?

```
double d[4][3];
int i,j;
for (i=0; i<4; i++)
for (j=0; j<3; j++)
if (j == 0)
d[i][j]=(double)i / 10.0;
else
d[i][j]=d[i][j-1]+(double)i+2.0;
printf( "%lf\n",d[3][2] );
```

# 10. Write code to “de-vowel” an input string. Assume that the user provides input containing only the characters a through z (and all lowercase). Your code should create an output string that deletes all vowels from the input string, pushing the letters together to fill any gaps. For example, given the input “theturtleandthehare” your code should print out “thtrtlndththr”.

Your program should create an output string from the input string, before presenting its output, and should include the following lines:

```
char input[80], output[80];
printf( “Enter a string: ” );
scanf( "%s", input );
```

# 11. Write out the memory map for the following code, providing all values at the end of execution. Assume the user enters 8654115 at the prompt. How many total bytes does this code declare for variables?

```
main()
{
char x[3][8];
int j,length;
float number;
double avg;
for (j=0; j<3; j++)
if (j == 0)
{
printf(“Enter input string: ”);
scanf(“%s”,x[0]);
```