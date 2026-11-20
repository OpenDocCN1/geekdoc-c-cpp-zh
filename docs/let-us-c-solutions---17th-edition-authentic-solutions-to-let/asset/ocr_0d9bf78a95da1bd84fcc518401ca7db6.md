```
scanf("%f", &book[count].price);

printf("\nIssued / Not Issued (0/1) :");

scanf("%d", &book[count].flag);

if ((book[count].flag != 0) && (book[count].flag != 1))
{
    printf("\nImproper Status");

    return;
}

count++;
printf("\nBook details entered");
}

/* function to display books' info */
void disp_book()
{
    int i;
    printf("\nDetails of %d books in the library.", count);
    for (i = 0; i < count; i++)
    {
        printf("\nName of the book: %s", book[i].book_title);
        printf("\nName of author: %s", book[i].author_name);
        printf("\nAccession number: %d", book[i].accno);
        printf("\nPrice of the book: %f", book[i].price);
        printf("\nStatus of the book:");
        book[i].flag == 0 ? printf("Issued") : printf("Available");
        printf("\n\n");
    }
}
```