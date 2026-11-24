```
//rename the file copy.c to original name
rename("copy.c", filename);
//Now print the content of file after deletion
printf("\nThe contents of file after being modified are as follows:\n");
fptr1 = fopen(filename, "r");
while ((ch = getc(fptr1))!= EOF)
{
    printf("%c", ch);
}
fclose(fptr1);
return 0;
}
```

# OUTPUT

```
Enter file name: ece2.txt
Plastic bags are a major cause of environmental pollution.
Plastic as a substance is non-biodegradable and thus remain in the environment for hundreds
of years.
It has become very essential to ban plastic bags before they ruin our planet completely.
Many countries around the globe have either put a ban on the plastic bag or Levi tax on it.
However, the problem hasn't been solved completely because the implementation of these
measures hasn't been as successful.
Enter the line number to be deleted:3
The contents of file after being modified are as follows:
Plastic bags are a major cause of environmental pollution.
Plastic as a substance is non-biodegradable and thus remain in the environment for hundreds
of years.
Many countries around the globe have either put a ban on the plastic bag or Levi tax on it.
However, the problem hasn't been solved completely because the implementation of these
measures hasn't been as successful
```

# Example 6: C Program to count number of vowels, Numbers, Special Symbols and Consonants in a given text file.

```
#include <stdio.h>
int main()
{
```