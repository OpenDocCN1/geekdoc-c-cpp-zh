
address that cannot be the address of any allocated object, and various C libraries give the name NULL to 0, so that one can write in C:

```
int* x = NULL;
```

Other languages generally reserve a special symbol for this address (null in Java and Ada, nil in Pascal), so that it cannot be used as an identifier.10 With this initialization, x can be tested to see if it points to an allocated object:

```
if (x != NULL) *x = 2;
```

For x to point to an allocated object, we must manually allocate it by the use of an allocation routine. Again, C is unusual in that there is no built-in allocation routine specified by the language, but the stdlib library module contains several functions to allocate and deallocate memory. The most commonly used of these are the malloc (for memory allocation) and free functions. Thus,

```
x = (int*) malloc(sizeof(int));
```

allocates a new integer variable and at the same time assigns its location to be the value of x. The malloc function returns the location it allocates and must be given the size of the data for which it is to allocate space. This can be given in implementation-independent form using the built-in sizeof function, which is given a data type and returns its (implementation-dependent) size. The malloc function must also be cast to the data type of the variable to which its result is being assigned, by putting the data type in parentheses before the function, since the address it returns is an anonymous pointer (a void* in C). (Casts and anonymous pointers are explained in Chapter 8.)

Once x has been assigned the address of an allocated integer variable, this new integer object can be accessed by using the expression *x. The variable x is said to be dereferenced using the unary * operator.17 We can then assign integer values to *x and refer to those values as we would with an ordinary variable, as in:

```
*x = 2;
printf("%d\n",*x);
```

*x can also be deallocated by calling the free procedure, as in:

```
free(x);
```

(Note that dereferencing is not used here, although it is *x that is being freed, not x itself.)

C++ simplifies the dynamic allocation of C by adding built-in operators new and delete, which are reserved names. Thus, the previous code in C++ would become:

```
int* x = new int; // C++
*x = 2;
cout << *x << endl; // output in C++
delete x;
```

10 Though technically, null is a literal, in practice there is little difference between this literal use and that of a reserved word.

17 While this use of * is made to look similar to the way x is defined, this is an entirely different use of the * symbol from its purpose in a declaration.

Note the special syntax in this code—new and delete are used as unary operators, rather than functions, since no parentheses are required. Pascal is similar to C++, only the delete procedure is called dispose.

To allow for arbitrary allocation and deallocation using new and delete (or malloc and free), the environment must have an area in memory from which locations can be allocated in response to calls to new, and to which locations can be returned in response to calls to delete. Such an area is traditionally called a heap (although it has nothing to do with the heap data structure). Allocation on the heap is usually referred to as dynamic allocation, even though allocation of local variables is also dynamic, as we have seen. To distinguish these two forms of dynamic allocation, allocation of local variables according to the stack-based scheme described earlier is sometimes called stack-based or automatic, since it occurs automatically under control of the runtime system. (A more appropriate term for pointer allocation using new and delete might be manual allocation, since it occurs under programmer control.)

In a typical implementation of the environment, the stack (for automatic allocation) and the heap (for dynamic allocation) are kept in different sections of memory, and global variables are also allocated in a separate, static area. Although these three memory sections could be placed anywhere in memory, a common strategy is to place the three adjacent to each other, with the global area first, the stack next, and the heap last, with the heap and stack growing in opposite directions (to avoid stack/heap collisions in case there is no fixed boundary between them). This is usually depicted as shown in Figure 7.32.

![](img/85124354cf8e5cf8b578cdba2a298d9b_300_0.png)

Figure 7.32 Structure of a typical environment with a stack and a heap

Note that, although the heap is shown as growing in only one direction, storage can be released anywhere in the allocated part of the heap, and that storage needs to be reusable. Thus, a simple stack protocol will not work for the heap. Chapter 10 discusses this question in more detail.

A further complication in the management of the heap is that many languages require that heap deallocation be managed automatically (like the stack, except that allocation may still be under user control). For example, virtually all functional languages require that the heap be completely automatic, with no allocation or deallocation under programmer control. Java, on the other hand, places allocation, but not deallocation, under programmer control. Java also further restricts heap allocation to objects only, that is, variables of reference types. Thus, the previous example code would look as follows in Java:

```
// in Java must use class Integer, not int
// also, cannot allocate without assigning a value
Integer x = new Integer(2);
// print the actual integer value of x, i.e. 2
System.out.println(x);
// no delete operation allowed
```

Note how this code also does not have any explicit dereferencing (such as *x in C); Java forbids the use of such dereferencing—indeed, it is not even part of Java's syntax, as there is no “dereference” operator.

Languages like Java and the functional languages, such as Scheme, ML, and Haskell, do not allow much programmer control over heap allocation and deallocation, nor explicit pointer manipulation, such as dereferencing. The reason for this is that these are all inherently unsafe operations and can introduce seriously faulty runtime behavior that is very difficult to analyze and fix (as any C or C++ programmer can attest). Moreover, such faulty program behavior can, if extreme enough, compromise the entire operating system of a computer and cause an entire system or network to fail, or, worse, to act in malicious ways. For example, one entry point for computer viruses has traditionally been the unsafe access to addresses allowed by explicit pointer references in programs. This inherent lack of safety for heap allocation is studied further in Section 7.7.

One final, somewhat unusual, example of a language mechanism for heap allocation is that of Ada. Ada also has a new operation but no corresponding delete operation, similar to Java. However, Ada allows a delete operation to be user-defined using a standard language utility called Ada.Unchecked_Deallocation. This makes it more difficult for the programmer to use, as well as alerting anyone reading the code that this code is potentially unsafe, while at the same time allowing explicit programmer control of this feature as in C/C++. Figure 7.33 shows the preceding Java example rewritten in Ada (in its own block, to provide for the necessary declarations).

```
(1) declare
(2)   type Intptr is access Integer;
(3)   procedure delete_int is
(4)     new Ada.Unchecked_Deallocation(Integer,Intptr);
(5)   -- generic procedure instantiation in Ada
-- see Chapter 8
(6) x: IntPtr := new Integer;
(7) begin
(8) x.all := 2;
(9) put(x.all); new_line;
(10) delete_int(x);
(11) end;
```

Figure 7.33 Ada code showing manual dynamic deallocation

Note how the keyword access is used in Figure 7.33 (line 2) to indicate a pointer, and the dereference operator (line 8 of Figure 7.33) is .all. This comes from the expectation of Ada (as with Java) that heap allocation will be used primarily for record (class) structures. The .all refers to all fields (in our case, there are no fields, only an integer, but one must still use the dereferencer). Unlike Java, Ada does not require x to be a record, however.

To summarize, in a block-structured language with heap allocation, there are three kinds of allocation in the environment: static (for global variables), automatic (for local variables), and dynamic (for heap allocation). These categories are also referred to as the storage class of the variable. Some languages, such as C, allow a declaration to specify a storage class as well as a data type. Typically, this is used in C to change the allocation of a local variable to static:

```
int f(){
static int x;
...
}
```

Now x is allocated only once, and it has the same meaning (and value) in all calls to f. This combination of local scope with global lifetime can be used to preserve local state across calls to f, while at the same time preventing code outside the function from changing this state. For example, Figure 7.34 shows the code for a function in C that returns the number of times it has been called, together with some interesting main program code.

```
(1) int p(){
(2) static int p_count = 0;
(3) /* initialized only once - not each call! */
(4) p_count += 1;
(5) return p_count;
(6) }
(7) main(){
(8) int i;
```

Figure 7.34 C program demonstrating the use of a local static variable (continues)
