```
{
if (aut_ano == 1)
{
if (book[i].accno == accno)
dec++;
else
continue;
}
else
break;
}
printf ("\nName of the book: %s", book[i].book_title);
printf ("\nName of author: %s", book[i].author_name);
printf ("\nAccession num of book: %d", book[i].accno);
printf ("\nPrice of the book: %f", book[i].price);
printf ("\nStatus of the book:");
book[i].flag == 0 ? printf ("Issued") : printf ("Available");
printf ("\n\n");
}
if (dec == 0)
printf ("\nNo such book");
}
/* Function to sot books by accession number */
void sortbyano()
{
qsort ((struct library *) book, count, sizeof (book[0]), sort_function);
```