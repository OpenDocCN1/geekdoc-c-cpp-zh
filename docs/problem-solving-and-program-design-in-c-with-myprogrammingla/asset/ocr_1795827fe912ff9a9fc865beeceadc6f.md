# FIGURE 8.20 (continued)

```
default:
printf("Invalid edit command '%c'\n", command);
}
return (source);
}
}
/*
* Prompt for and get a character representing an edit command and
* convert it to uppercase. Return the uppercase character and ignore
* rest of input line.
*/
char
get_command(void)
{
char command, ignore;
printf("Enter D(elete), I(Insert), F(Find), or Q(uit)> ");
scanf(" %c", &command);
do
ignore = getchar();
while (ignore != '\n');
return (toupper(command));
}
/*
* Returns source after inserting to_insert at position index of
* source. If source[index] doesn't exist, adds to_insert at end of
* source.
* Pre: all parameters are defined, space available for source is
* enough to accommodate insertion, and
* strlen(source) - index < MAX_LEN
* Post: source is modified and returned
*/
char *
insert(char *source, /* input/output - target of insertion */
const char *to_insert, /* input - string to insert */
```