```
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
}
```