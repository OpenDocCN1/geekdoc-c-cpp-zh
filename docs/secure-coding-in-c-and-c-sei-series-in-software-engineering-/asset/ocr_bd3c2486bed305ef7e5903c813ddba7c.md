```
01 int main(int argc, char *argv[]) {
02   static char bad_chars[] = "/ ;|<>&`t";
03   char * user_data;
04   char * cp; /* cursor into example string */
05
06   user_data = getenv("QUERY_STRING");
07   for (cp = user_data; *(cp += strcspn(cp, bad_chars));)
08     *cp = '_';
09   exit(0);
10 }
```