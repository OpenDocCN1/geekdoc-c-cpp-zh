+   object
+   lifetime from entry to exit of block

For such an object that does not have a variable length array type, its lifetime extends from entry into the block with which it is associated until execution of that block ends in any way.

+   identifier 418
+   scope begins 418
+   block scope 419
+   synonym

# Commentary

While the lifetime of an object may start on entry into a block, its scope does not start until the completion of the declarator that defines it (an objects scope ends at the same place as its lifetime).

# C++

+   3.7.2p1

> *The storage for these objects lasts until the block in which they are created exits.*

+   5.2.2p4

> *The lifetime of a parameter ends when the function in which it is defined returns.*

+   6.7p2

> *Variables with automatic storage duration declared in the block are destroyed on exit from the block (6.6).*

Which is a different way of phrasing 3.7.2p1.

+   3.8p1

> *The lifetime of an object of type T begins when:*
> 
> — *storage with the proper alignment and size for type T is obtained*, and
> 
> ... .
> 
> *The lifetime of an object of type T ends when:*
> 
> — *the storage which the object occupies is reused or released.*

The C++ Standard does not appear to completely specify when the lifetime of objects created on entry into a block begins.

# Other Languages

All arrays in Java, Awk, Perl, and Snobol 4 have their length decided during program execution (in the sense that the specified size is not used during translation even if it is a constant expression). As such, the lifetime of array in these languages does not start until the declaration, or statement, that contains them is executed.

# Common Implementations

Most implementations allocate the maximum amount of storage required, taking into account their definitions within nested blocks, on function entry. Such a strategy reduces to zero any storage allocation overhead associated with entering and leaving a block, since it is known that once the function is entered the storage requirements for all the blocks it contains are satisfied. Allocating and deallocating storage on a block-by-block basis is usually considered an unnecessary overhead and is rarely implemented. In:

```
1   void f(void)
2   {
3       int loc_1;            /* block 1 */
4   
5       {                   /* block 2 */
6           long loc_2;
7       }
8   
9       {                   /* block 3 */
10          double loc_3;
11      }
12  }
```

v 1.2

June 24, 2009