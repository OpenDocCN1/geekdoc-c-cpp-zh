For example, if p is a list iterator, you can traverse through the elements of the list by doing ++p or --p, but you cannot use the addition or subtraction operator; p+n and p-n do not work.

# Adding and Removing Elements

A list supports the same add element and remove element methods as a vector, including push_back(), pop_back(), emplace(), emplace_back(), the five forms of insert(), the two forms of erase(), and clear(). Like a deque, it also provides push_front(), emplace_front(), and pop_front(). All these methods (except for clear()) run in constant time, once you've found the correct position. Thus, a list could be appropriate for applications that perform many insertions and deletions from the data structure, but do not need quick index-based element access. And even then, a vector might still be faster. Use a performance profiler to make sure.

# List Size

Like deques, and unlike vectors, lists do not expose their underlying memory model. Consequently, they support size(), empty(), and resize(), but not reserve() or capacity(). Note that the size() method on a list has constant complexity, which is not the case for the size() method on a forward_list (discussed later).

# Special list Operations

A list provides several special operations that exploit its quick element insertion and deletion. This section provides an overview and examples. Consult a Standard Library Reference for a thorough reference of all the methods.

# Splicing

The linked-list characteristics of a list allow it to splice, or insert, an entire list at any position in another list in constant time. The simplest version of this method works as follows:

```
// Store the a words in the main dictionary.
list<string> dictionary{ "aardvark", "ambulance" };
// Store the b words.
list<string> bWords{ "bathos", "balderdash" };
// Add the c words to the main dictionary.
dictionary.push_back( "canticle" );
dictionary.push_back( "consumerism" );
// Splice the b words into the main dictionary.
if ( bWords.empty() ) { // nothing to do
    // an empty list has no end to the last b word.
    // so iteratorB == --cend( bWords );
}
// Iterate up to the spot where we want to insert b words.
auto it = cegin( dictionary );
for ( ; it != cend( dictionary ); ++it ) {
    if ( *it > *iterLastB ) {
        break;
    }
}
// Add in the b words. This action removes the elements from bWords.
dictionary.splice( it, bWords );
}
```