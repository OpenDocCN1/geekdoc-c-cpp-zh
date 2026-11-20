For example, if character read from the source file is 'A', then convert this into a new character by offsetting 'A' by a fixed value, say 128, and then writing the new character to the target file.

Program:

```
/* Encrypt / Decrypt a file using offset cipher */

include <stdio.h>

FILE *fs, *ft;

void code();
void decode();

int main (int argc, char *argv[])
{
if (argc != 4)
{
puts ("Improper usage. Correct usage is:\n");
puts ("CH11GF1 <C/D>\n");
exit (1);
}

fs = fopen (argv[1], "r");
if (fs == NULL)
{
printf ("Cannot open source file\n");
puts (argv[1]);
exit (2);
}

ft = fopen (argv[2], "w");
if (ft == NULL)
{

```