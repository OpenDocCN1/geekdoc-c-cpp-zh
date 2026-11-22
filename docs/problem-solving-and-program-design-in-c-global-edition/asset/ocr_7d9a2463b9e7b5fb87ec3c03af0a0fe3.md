# FIGURE 8.20 (continued)

```
int index) /* input - position where to_insert
is to be inserted */
{
char rest_str[MAX_LEN]; /* copy of rest of source beginning
with source[index] */
if (strlen(source) <= index) {
strcat(source, to_insert);
} else {
strcpy(rest_str, &source[index]);
strcpy(&source[index], to_insert);
strcat(source, rest_str);
}
return (source);
}

/*
* Returns index of first occurrence of to_find in source or
* value of NOT_FOUND if to_find is not in source.
* Pre: both parameters are defined
*/
int
pos(const char *source, /* input - string in which to look for to_find */
const char *to_find) /* input - string to find */
{
int i = 0, find_len, found = 0, position;
char substring[MAX_LEN];

find_len = strlen(to_find);
while (ifound && i <= strlen(source) - find_len) {
strncpy(substring, &source[i], find_len);
substring[find_len] = '\0';

if (strcmp(substring, to_find) == 0)
found = 1;
else
++i;
}
```