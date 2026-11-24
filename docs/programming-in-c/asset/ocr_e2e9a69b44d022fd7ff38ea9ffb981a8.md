```
char alpha[80];
FILE *fr,*fw;
fw=fopen ("ws.doc","wb");
for(i=0; i<3; i++)
{
printf("Enter a line up to 80 characters\n");
gets (alpha);
puts (alpha, fw);
}
fclose (fw);
fr=fopen ("ws.doc", "rb");
while
(
fgets (alpha, 40, fr) !=NULL)
{
puts (alpha);
fclose (fr);
}
```

3. Extend the personal file of employees for the following:

+   (a) to modify employee record
+   (b) to delete employee records
+   (c) to sort employee records on their name
+   (d) to maintain a leave record for each employee
+   (e) to calculate the superannuation of each employee