```
struct master /* Master file structure */
{
int rollno;
char name[20];
};
struct transaction /* Transaction file structure */
{
char code;
int rollup;
char name1[20];
};
struct master student, newstudent;
struct transaction add_del;
int msz = sizeof (struct master);
mf = fopen ("master.dat", "r");
if (mf == NULL)
{
puts ("Unable to open master file\n");
exit (1);
}
tf = fopen ("transact.dat", "r");
if (tf == NULL)
{
puts ("Unable to open transaction file\n");
fclose (mf);
exit (2);
```