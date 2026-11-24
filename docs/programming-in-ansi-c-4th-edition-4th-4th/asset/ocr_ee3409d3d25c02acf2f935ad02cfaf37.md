```
#include <stdio.h>
#include <string.h>
struct record
{
    char    author[20];
    char    title[30];
    float   price;
    struct
    {
        char    month[10];
        int     year;
    } date;
    char    publisher[10];
    int     quantity;
};
```

```
void look_up(struct record table[], char s1[], char s2[], int m)
{
    int     title[30], author[20];
    int     index, no_of_records;
    char    response[10], quantity[10];
    struct record book[] =
    {
        {"Ritchie", "C Language", 45.00, "May", 1977, "PHI", 10},
        {"Kochan", "Programming in C", 75.50, "July", 1983, "Hayden", 5},
        {"Balagurusamy", "BASIC", 30.00, "January", 1984, "TMH", 10},
        {"Balagurusamy", "COBOL", 60.00, "December", 1988, "Macmillan", 25}
    };
    no_of_records = sizeof(book) / sizeof(struct record);
    do
    {
        printf("Enter title and author name as per the list\n");
        printf("\nTitle : ");
        get(title);
        printf("Author: ");
        get(author);
        index = look_up(book, title, author, no_of_records);
        if(index == -1)
            /* Book found */
            printf("\n\n%s %s %f %s\n",
                   book[index].author,
                   book[index].title,
```

```
main()
{
    char title[30], author[20];
    int index, no_of_records;
    char response[10], quantity[10];
    struct record book[] =
    {
        ...
    };
    ...
```

```
book[index].price,
book[index].date.month,
book[index].date.year,
book[index].publisher;
printf("Enter number of copies:");
get(quantity);
if(atoi(quantity) < book[index].quantity)
{
    printf("Cost of %d copies = %2f\n", atoi(quantity),
           book[index].price * atoi(quantity));
    else
    printf("\nRequired copies not in stock\n");
}
else
    printf("\nBook not in list\n");
printf("\nDo you want any other book? (YES / NO):");
get(response);
while(response[0] == 'Y' || response[0] == 'y');
    printf("\n\nThank you. Good bye\n");
}
```

```
void get(char string [])
{
    char c;
    int i = 0;
    do
    {
        c = getchar();
        string[i++] = c;
    } while(c != '\n');
    string[i-1] = '\0';
}
```

```
int look_up(struct record table[], char s1[], char s2[], int m)
{
    int i;
    for(i = 0; i < m; i++)
    {
        if(strcmp(s1, table[i].title) == 0 &&
           strcmp(s2, table[i].author) == 0)
        {
            book_found = 0;
            return(i);
        }
        /* book not found */
    }
    return(-1);
}
```