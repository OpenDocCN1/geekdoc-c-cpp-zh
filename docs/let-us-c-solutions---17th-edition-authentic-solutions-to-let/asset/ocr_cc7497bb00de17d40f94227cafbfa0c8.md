Program:

```
/* To Read file in binary mode and display its contents */
#include <stdio.h>
int main()
{
struct donors
{
char name[21];
char address[41];
int age;
char bloodtype;
};
struct donors hospital;
FILE *fp;
fp = fopen ("hospital.dat", "rb");
if (fp == NULL)
{
puts ("Cannot open file\n");
exit (1);
}
while (fread (&hospital, sizeof (hospital), 1, fp) == 1)
{
if (hospital.age < 25 && hospital.bloodtype == '2')
printf ("%s %s %d %c\n", hospital.name, hospital.address, hospital.age, hospital.bloodtype);
}
fclose (fp);
```