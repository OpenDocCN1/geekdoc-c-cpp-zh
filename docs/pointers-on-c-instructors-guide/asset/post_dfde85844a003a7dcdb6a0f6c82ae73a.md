
```c
struct NODE *
sll_reverse( struct NODE *current )
{
    struct NODE     *previous;
    struct NODE     *next;

    for( previous = NULL; current != NULL; current = next ) {
        next = current->link;
        current->link = previous;
        previous = current;
    }

    return previous;
}
```

### Solution 12.4 sll_rev.c

- 6. Note the chains of indirection in this program: this->bwd->fwd and this->fwd->bwd: if either of these expressions had been used more than once, it might have been better to create temporary variables to hold the values instead.

```c
/**
 * Remove a specified node from a doubly linked list.  The first argument points
 * ** to the root node for the list, and the second points to the node to be
 * * removed.  TRUE is returned if it can be removed, otherwise FALSE is returned.
 */
#include <stdio.h>
#include <assert.h>
#include "doubly_linked_list_node.h"

#define FALSE 0
#define TRUE 1

int
dll_remove( struct NODE *rootp, struct NODE *delete )
{
    register Node   *this;

    assert( delete != NULL );

    /**
     * Find the node in the list and return FALSE if it is not there.
     * Otherwise, delete it and return TRUE.
     */
    for( this = rootp->fwd; this != NULL; this = this->fwd )
        if( this == delete ) {
            break;
        }

    if( this == delete ) {
/*
 * Update fwd pointer of the previous node.
 */
if ( this->bwd == NULL )
    rootp->fwd = this->fwd;
else
    this->bwd->fwd = this->fwd;

/*
 * Update bwd pointer of the next node.
 */
if ( this->fwd == NULL )
    rootp->bwd = this->bwd;
else
    this->fwd->bwd = this->bwd;

free( this );
return TRUE;
}
else
    return FALSE;
}
```

- 7. The fact that nodes in the two lists differ in structure precludes using a single insertion function for both lists; this is unfortunate, as the same logic is needed in each case. The declarations in the solution below should be in an include file if they are needed by any other source files.

```c
/*
 * Insert a word into a concordance list.  The arguments are a pointer to the
 * location that points to the first node in the list, and a string containing
 * the word to be inserted.  The function returns TRUE if the string begins with
 * a letter and was inserted into the list, else FALSE.
 */
#include <stdio.h>
#include <ctype.h>
#include <string.h>
#include <malloc.h>

#define TRUE  1
#define FALSE 0

/*
 * Declaration for the secondary node that holds an individual word.
 */
typedef struct WORD {
    char    *word;
    struct WORD   *next;
} Word;

/*
 ** Declaration for the primary node that heads a list of words.
 */
typedef struct LIST {
    char     letter;
    struct LIST *next;
    Word     *word_list;
} List;

int
concordance_insert( List **listp, char *the_word )
{
    int     first_char;
    List    *current_list;
    Word    *current_word;
    Word    **wordp;
    int     comparison;
    Word    *new_word;

    /*
     ** Get the first character of the word and make sure it is valid.
     */
    first_char = *the_word;
    if( !islower( first_char ) )
        return FALSE;

    /*
     ** First, find the word list that begins with the right letter. If it
     ** does not exist, create a new one and add it.
     */
    while( ( current_list = *listp ) != NULL
        &&  current_list->letter < first_char )
        listp = &current_list->next;

    /*
     ** If current_list is NULL or points to a node with a letter larger
     ** than what we want, we've got to create a new word list and insert it
     ** here in the primary list.
     */
    if( current_list == NULL || current_list->letter > first_char ) {
        List    *new_list;

        new_list = (List *)malloc( sizeof( List ) );
        if( new_list == NULL )
            return FALSE;

        new_list->letter = first_char;
        new_list->word_list = NULL;
        new_list->next = current_list;
        *listp = new_list;
        current_list = new_list;
    }

/*
** current_list now points to the node that heads the proper word list.
** Search down through it looking for our word.
*/
wordp = &current_list->word_list;
while( ( current_word = *wordp ) != NULL ){
    comparison = strcmp( current_word->word, the_word );
    if( comparison >= 0 )
        break;
    wordp = &current_word->next;
}

/*
** If current_word not NULL and comparison is 0, the word already is in
** the list.
*/
if( current_word != NULL && comparison == 0 )
    return FALSE;

/*
** Create a new node for the word.
*/
new_word = (Word *)malloc( sizeof( Word ) );
if( new_word == NULL )
    return FALSE;

new_word->word = malloc( strlen( the_word ) + 1 );
if( new_word->word == NULL )
    return FALSE;

strcpy( new_word->word, the_word );

/*
** Link the new node into the list.
*/
new_word->next = current_word;
*wordp = new_word;

return TRUE;
}
```

## 13.1 Questions

- 2. As with all pointer arithmetic, the value one is scaled to the size of whatever the pointer is pointing at, which in this case is a pointer to a character. The result is that `ptr` is advanced to point at the next element of the array.

- 3. It is a pointer to a pointer to a pointer to an integer, and is used like this:

![](img/86a3d135c127222c17238ef0fdad8497_80_0.png)

The expression ***arg gets the value of the integer.

- 5. a. The address of p.
- b. The entire value (both fields) of p.
- c. The value of the x field of p.
- d. The address of the variable a.
- e. Illegal, as p is not a pointer to a structure.
- f. Illegal, as p is not a pointer to a structure.
- g. The value stored in a, which is the address of p.
- h. -> has higher precedence than *, so this is the same as *(b->a), which is illegal because b is not a pointer to a structure.
- i. -> has higher precedence than *, so this is the same as *(b->x), which is illegal because b is not a pointer to a structure.
- j. Illegal, as p is not a pointer to a structure.
- k. (*b) gives the value of a, so this is equivalent to a->a, which is illegal because the structure to which a points has no field which is named a.
- l. (*b) gives the value of a, so this is equivalent to a->x, which gives the value of the x field of p.
- m. *b gives the value of a, so this is equivalent to *a, which gives the entire value (both fields) of p.

- 6. a. Copies the values from y into x.
- b. Illegal, as a is a pointer but y is not.
- c. Copies the pointer value from b into a.
- d. Illegal, as a is a pointer but *b is not.
- e. Copies the values from y into x.

- 8. If the filename exceeds 15 characters (this one does not), it will overflow the memory allocated to hold the string literal. If the initial value of the pathname is ever changed, you must remember to change the literal constant ten also. But the real problem is that it overwrites the string literal, the effects of which are not defined by the Standard. The solution is to declare pathname as an array, not a pointer.

- 9. The array is only as large as needed to hold its initial value, so appending anything to it overflows the memory array, probably overwriting some other variables. The solution is to make the array enough larger than the initial value to hold the longest filename that will be appended to it later. A potential problem is the use of strcat; if this pathname prefix is supposed to be used with several different filenames, appending the next one with strcat will not produce the desired result.

- 10. If the string in filename is longer than nine characters, it will overflow the array. If the length of a pathname has an upper bound, the array should be declared at least that large. Otherwise, the length of the filename can be computed and used to obtain memory dynamically.

## 13.2 Programming Exercises

- 2. This function is probably not terribly useful, as it is nearly as easy to traverse the list on your own as it is to call a general purpose function to do it. On the other hand, the paradigm is valuable enough to justify this exercise. Note that the function still needs to know where the link is in the node structure, so it isn’t all that general after all.

```c
/*
 ** Traverse a singly linked list. The callback function will be called for each
 ** node in the list, and it will be passed a pointer to the current node.
 */
#include "node.h"
#include <stdio.h>
```
