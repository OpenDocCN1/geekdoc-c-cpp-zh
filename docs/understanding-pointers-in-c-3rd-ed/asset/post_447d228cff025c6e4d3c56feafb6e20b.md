
```c
strcpy ( ( *sr ) -> data, f ) ;
p = ( char * ) malloc ( ( strlen ( l ) + 1 ) ) ;
if ( p == NULL )
{
    printf ( "\nout of memory" ) ;
    exit ( 1 ) ;
}
strcpy ( p, l ) ;
( *sr ) -> loc = p ;
}
else
{
    flag = strcmp ( ( *sr ) -> data, f ) ;
    if ( flag == 0 )
    {
        printf ( "org : %s", ( *sr ) -> loc ) ;
        if ( strlen ( ( *sr ) -> loc ) > 4 )
            printf ( "\n" ) ;
        printf ( "%s\n", ( *sr ) -> data ) ;
        printf ( "dup : %s", l ) ;
        if ( strlen ( l ) > 4 )
            printf ( "\n" ) ;
        printf ( "%s\n\n", f ) ;
    }
    else if ( flag < 0 )
        insert ( &( ( *sr ) -> leftchild ), l, f ) ;
    else
        insert ( &( ( *sr ) -> rightchild ), l, f ) ;
}
return ;
}
```

To locate duplicate names we have created a binary tree. As each directory on the disk is visited, the files present in it are inserted one by one into the binary tree. During this insertion if it is found that the filename already exists in the tree then its original and new path both are displayed.

The btreenode structure is used to represent a node in the binary tree. The data field of the node is used for storing the file name and a character pointer (char *loc) to store the path name or location of the file.

For searching the filename we would be required to frequently switch between directories. Once the execution of the program is finished it should correctly restore the current directory to the same value as it was at the beginning of the program. So before we call any functions we have stored the current directory in a buffer by calling getcwd() (get current working directory). This buffer is used (just before main() ends) to restore the current directory by calling chdir() (change directory).

The heart of the program is the recursive function disktree(). It recursively traverses all the directories present in the disk. The function first gets the current directory and stores it in a buffer. This buffer will be later required for passing the value to the insert() function and also to switch back to the parent directory after all the sub-directories have been traversed.

The standard library functions findfirst() and findnext() have been used to search files. If the attribute of a directory entry is FA_DIREC and the size is zero then it signifies that it is a directory. The program switches to this directory using chdir() and calls disktree() again. When the control returns to this point again, chdir() is called to change the directory to the parent. On the other hand, if a file is found, it is inserted in the binary tree using the insert() function. The insert() function inserts a new node in a binary search tree. The first parameter passed to it is a pointer to pointer. We initially pass the only global pointer bt which holds the entire tree. Note that bt is initialized to NULL at the beginning of program. The second parameter is a pointer to string containing the location of the filename, whereas, the third is a pointer to the name of the file itself.

The statement if ( *sr == NULL ) tests whether the tree is empty or not. If the tree is empty, memory is allocated for a node using malloc( ). The leftchild and rightchild are set to NULL. The filename is copied in the data part of the node by strcpy( ). The location of the filename can't be simply copied to the node as the data member loc of btreenode isn't an array but a pointer. So using a character pointer firstly memory equivalent to the string's length is allocated. The string is then copied inside the loc pointer.

If the tree is non-empty the filename contained in f is compared with the data of the first node using strcmp( ). If the return value of strcmp( ) is zero it means that filename is already present so we print the already existing node's data i.e. filename and location and report it as original file. We also print the current filename f and location loc and report it as duplicate. These being duplicates they aren't inserted in the tree. If the return value of strcmp( ) is less than zero we call insert( ) function with the first parameter as ( *sr ) -> leftchild to add this new file as a child of the current node. On the other hand if the return value of strcmp( ) is greater than zero then the new file is added as right child of the current node.

Thus using a binary search tree we are able to quickly locate files with duplicate names while building the tree.

## Hashing

Suppose you want to write an application that generates 1000 random numbers in the range 1 to 32,767. All the random numbers are required to be unique. For example, once the number 511 is generated, it can't be generated again. You propose to use a random number generating function rand( ) that doesn't generate unique numbers and devise a scheme to reject the previously generated random numbers. Hence you need to remember the random numbers that you generate. It is wasteful to use a 32,767-element boolean array for this purpose. And if you use linked list, the amount of time to figure out if the number is already generated increases as the linked list grows. In such a situation a technique hashing can be used. Here we will partition the hash table into 32 buckets. Each bucket will hold numbers in a specific range. For example, random numbers in the range 0 to 1000 would be stored in bucket 0, numbers in the range 1001 to 2000 would be stored in bucket 1, etc. We will store these numbers in a linked list attached to each bucket. This arrangement is shown in the following Figure 7.5.

![](img/6577173eed0a4e69b21775a979fdd704_240_0.png)

Figure 7.5

While searching a number first we would reach an appropriate bucket and then search the number in the linked list associated with it. Given below is a program that implements this hashing technique.

```c
/* Program 89 */
/* program to generate unique random no's using hashing */
#include "alloc.h"
#include "stdio.h"

struct node
{
    int data ;
    struct node *link ;
} ;

struct node *bucks[33] ;

void addtolist ( int, int ) ;
void printlist ( void ) ;
int search_list ( int, int ) ;

main( )
{
    int num, sflag ;
    char ch ;

    clrscr( ) ;
    randomize( ) ;

    while ( 1 )
    {
        printlist( ) ;

        printf ( "\nDo you want to generate a random num ? (Y/N): " ) ;
        ch = tolower ( getch( ) ) ;

        if ( ch != 'y' )
            break ;

        num = random ( 32767 ) ;
        printf ( "\nRandom no. is %d", num ) ;

        sflag = search_list ( num / 1000, num ) ;

        if ( sflag )
            printf ( "\n%d is present in the List", num ) ;
        else
        {
            printf ( "\n%d not present", num ) ;
            printf ( "\nAdd it in the List (y/n): " ) ;
            ch = getche( ) ;

            if ( tolower ( ch ) == 'y' )
                addtolist ( num / 1000, num ) ;
        }
    }
}

void addtolist ( int index, int data )
{
    struct node *q, *r, *temp ;

    temp = q = bucks[ index ] ;

    r = malloc ( sizeof ( struct node ) ) ;
    r -> data = data ;

    /* if list is empty */
    if ( q == NULL || q -> data > data )
    {
        q = r ;
        q -> link = temp ;
        bucks[ index ] = q ;
    }
    else
    {
    /* traverse the list */
    while ( temp != NULL )
    {
        if ( ( temp -> data < data ) && ( temp -> link -> data > data )
        || ( temp -> link == NULL ) )
        {
            r -> link = temp -> link ;
            temp -> link = r ;
            return ;
        }
        temp = temp -> link ;
    }
    r -> link = NULL ;
    temp -> link = r ;
    }
}

int search_list ( int index, int data )
{
struct node *p ;
p = bucks[ index ] ;
if ( p == NULL )
return 0 ;
else
{
while ( p != NULL )
{
if ( p -> data == data )
return 1 ;
else
p = p -> link ;
}
return 0 ;
}
}

void printlist ( void )
{
struct node *p ;
int i ;
printf( "\nlist : " ) ;
for ( i = 0 ; i < 33 ; i++ )
{
p = bucks[i] ;
while ( p != NULL )
{
printf( "%d ", p -> data ) ;
p = p -> link ;
}
}
}
```

We have generated random numbers using the standard library function random( ). The statement struct node* bucks[33] defines an array of pointers. Each pointer in this array points to the linked list associated with that bucket. Thus bucks[0] will point to the linked list holding numbers in range of 0 to 1000, bucks[1] will point to the linked list holding numbers in range of 1001 to 2000, and so on. The array is declared global so that initially the all elements point to NULL.

While storing the random number we first go to the appropriate hash bucket and then search the number in the linked list associated with the bucket.
