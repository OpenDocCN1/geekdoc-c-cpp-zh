```
fclose (fptr);
return false;
}
Maze * mz = malloc(sizeof(Maze));
/* max = mz; */
mz -> numrow = numline;
mz -> numcol = numlinelen;
mz -> cells = malloc(sizeof(int *) * numline);
int indrow = 0;
int indcol = 0;
for (indrow = 0; indrow < numline; indrow ++)
{
(mz -> cells)[indrow] = malloc(sizeof(int) * maxlinelen);
// assume this malloc succeeds, do not check
for (indcol = 0; indcol < maxlinelen; indcol ++)
{
// set every cell to -1 (not reachable)
(mz -> cells)[indrow][indcol] = -1;
}
}
// return to the beginning of the file
fseek(fptr, 0, SEEK_SET);
indrow = 0;
indcol = 0;
int maxlength = 2 * numline * maxlinelen + 1;
while (indrow < numline)
{
bool breakline = false;
while (breakline == false)
{
onech = fgetc(fptr);
if (onech == EOF)
{ return false; } // should not happen
switch (onech)
{
case ' ': // corridor
case 'E': // exit
// possibly reachable
// make the value large enough and they must be reduced
// if the value does not reduce, it is not reachable
mz -> cells[indrow] [indcol] = maxlength;
break;
case 's': // starting point
mz -> cells[indrow] [indcol] = 0; // distance is 0
mz -> startrow = indrow;
mz -> startcol = indcol;
break;
case '\n':
breakline = true;
break;
}
```