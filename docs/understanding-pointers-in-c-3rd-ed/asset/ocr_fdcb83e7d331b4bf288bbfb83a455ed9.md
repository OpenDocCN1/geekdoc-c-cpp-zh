```
search_list ( int index, char *str )
{
    struct clist *p ;
    p = a[index] ;
    if ( p == NULL )
        return 0 ;
    else
    {
        while ( p != NULL )
        {
            if ( strcmp ( p -> name, str ) == 0 )
                return 1 ;
            else
                p = p -> link ;
        }
        return 0 ;
    }
}
```

To facilitate easy insertion of a new country name in the dictionary we have used linked list to maintain the names of countries. If one linked list is used to store all country names addition of a new country name to it would necessitate searching an appropriate point of insertion starting from the first name. This would involve an exhaustive search. This means if we are to insert a name like ‘Zimbabwe’, we will have to start the search from the first node. Ideally, we should be able to compare only those names that start with Z. Similarly, once the linked list is built, searching for a specific country in the list would again force us to start our search from the first node. Both these limitations have been overcome in our program. We have maintained 26 linked lists one for each alphabet. Each node in the linked list contains name of a country and pointer to the next node. The starting addresses of each linked list are stored in an array of pointers.

While adding a new country to the dictionary we have called the function addtolist( ). This function first picks up the starting address of the appropriate linked list from the array of pointers. Once this has been done it is just a matter of inserting a new node in this linked list. A similar procedure in adopted while searching for a name in the dictionary, the only difference being this time the search_list( ) function reports the presence or absence of the name in the linked list.

# Managing Database

A database file typically contains several records. Each record contains several items of information. Each item of information is known as a field. For creating and maintaining a database the fields are gathered into a structure and then the structure is written/read to/from disk using functions like fwrite( ) and fread( ). Often functions like addrec( ), modirec( ), delrec( ) and listrec( ) are written to perform operations like addition of new records, modification of existing records, deletion of existing records and listing of records respectively. However, all these operations and functions remain specific to the structure at hand. Most DBMS and RDBMS softwares permit us to create database files and perform operations on it in a more generic manner. That is we can create different database files to hold different types of structures and still perform the addition, modification, deletion and listing operations in a more generic way. We too can develop such a system easily. Given below is a program that achieves this.

```
/* Program 84 */
#include "stdio.h"
#include "string.h"
#include "alloc.h"
# include "dos.h"
struct
{
```