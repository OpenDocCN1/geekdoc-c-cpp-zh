```
int found=1;
char search[10];
list *a[4], *temp;
a[0]=calloc(1, sizeof(list));
strcpy(a[0]->item,"tamarind");
a[1]=calloc(1, sizeof(list));
strcpy(a[1]->item,"sweet");
a[0]->next=a[1];
a[2]=calloc(1, sizeof(list));
strcpy(a[2]->item,"tomoto");
a[1]->next=a[2];
a[3]=calloc(1, sizeof(list));
strcpy(a[3]->item,"mango");
a[2]->next=a[3];
printf("\nEnter the item to search\n");
scanf("%s", search);
/* now we traverse the list and search item name */
temp = a[0];
do
{
    found = strcmp(temp->item, search);
    temp=temp->next;
} while (temp && found);
if (found)
    printf("not found");
else
    printf(" found");
}
```

```
Result of program
Enter the item to search
sweet
found
```

We create an array of list with four items. Then the item to be searched is received from the keyboard. Now the list is traversed using a do..while loop. Initially, the first item is assigned to temp. Since the item to be searched is a string, as defined in the structure, we have to compare the string. Therefore, the command strcmp is used. When both the strings, i.e. the item to be searched and the item in the list match, then found will be equal to zero. When they do not match, it will be an integer or in other words, found will be true. Therefore, as soon as found is false, i.e., the strings match, we come out of the do..while loop. If found is true, then we print "not found". And if found is false, we print "found". The search will also terminate when there is no data item in temp i.e. the end of the list has been reached. Therefore, the program works correctly and the item can be searched using the linear search explained above.