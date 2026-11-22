Function do_edit uses a function that finds the position of one string in another (pos) for steps 3 and 9, a function that deletes a certain number of characters from a string (delete) for step 4, and a function that inserts one string in another (insert) for step 7.

# IMPLEMENTATION

Figure 8.20 shows a complete implementation of the text editor, and Fig. 8.21 shows a sample run. Read the helper functions pos, insert, and delete carefully as examples of functions that use C string library functions.

# FIGURE 8.20 Text Editor Program

```
/*
 * Performs text editing operations on a source string
 */
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define MAX_LEN 100
#define NOT_FOUND -1

char *delete(char *source, int index, int n);
char *do_edit(char *source, char command);
char get_command(void);
char *insert(char *source, const char *to_insert, int index);
int pos(const char *source, const char *to_find);

int
main(void)
{
    char source[MAX_LEN], command;
    printf("Enter the source string:\n ");
    gets(source);

    for (command = get_command();
    command != 'Q';
    command = get_command()) {
    do_edit(source, command);
    printf("New source: %s\n\n", source);
```