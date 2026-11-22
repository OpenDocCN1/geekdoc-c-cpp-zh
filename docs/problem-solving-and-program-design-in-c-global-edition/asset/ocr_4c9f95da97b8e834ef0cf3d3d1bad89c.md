# FIGURE 12.8 (continued)

```
/* Return function result */
return (product);
}
}
```

# exit Function

SYNTAX: exit(return_value);

EXAMPLE: /*
 * Gets next positive number from input
 * stream. Returns EOF if end of file
 * is encountered. Exits program with error
 * message if erroneous input is encountered.
 */

```
int get_positive(void)
{
    int n, status
    char ch;

    for (status = scanf("%d", &n);
         status == 1 && n <= 0;
         status = scanf("%d", &n)) {
    if (status == 0) {
        scanf("%c", &ch);
        printf("\n***function get_positive ");
        printf("reports ERROR in data at ");
        printf(">%c<***\n", ch);
        exit(1);
    } else if (status == EOF) {
        return (status);
    } else {
        return (n);
    }
}
```