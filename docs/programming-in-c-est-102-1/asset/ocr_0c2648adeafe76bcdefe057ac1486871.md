12
12
13
14
15
The sum of the array elements is 66 .

**Experiment 22:** Create a file and perform the following
i) Write data to the file
ii) Read the data in a given file & display the file content on Console
iii) append new data and display on console

```
/* Create a file and perform the following i) Write data to the file ii) Read the data in a given file & display the file content on Console iii) append new data and display on console */
#include <stdio.h>
int main()
{
FILE *fp;
char ch[100];
//opening the file before appending
fp = fopen("ecc1.txt", "w");
// Write content to file
fprintf(fp, "Welcome to SBCE.");
fclose(fp);
fp = fopen("ecc1.txt", "r");
printf("The file Before appending: ");
printf("%s", fgets(ch, 100, fp));
printf("\n");
fclose(fp);
// Append mode is been called
fp = fopen("ecc1.txt", "a");
// Write content to file
fprintf(fp, "A NACC accredited institution.");
fclose(fp);
```