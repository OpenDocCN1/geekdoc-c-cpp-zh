
- substrings, counting, 74-76
- strstr function, 73
- Struct and object, 195-199
- Structure, 85, 195-220, 221, 289
  - attribute, 195-216, 238, 257, 343
  - binary file and pointer, 234-236
  - binary search tree, 255-266
    - delete, 262
    - insert, 257-259
    - print, 260-262
    - search, 259-260
  - binary tree
    - child, 255
    - complete, 256
    - destroy, 264
    - distance, 256
    - full, 256
    - height, 256
    - insert, 257
    - leaf node, 256
    - parent, 256
    - root, 256
    - shape, 261
    - sibling, 255
    - subtree, 255
    - traverse, 264
  - constructor, 204-213
  - container, 238
- DateOfBirth, 211
- decimal digits, packing, 226-234
- DecPack, 230-234
- deep copy, 210, 213
- destructor, 204-210
- doubly linked list, 254
- instance, 195
- linked list
  - head, 239
  - insert, 247
  - merge, 248
  - queue, 246
  - read, 248
  - reverse, 252-253
  - save, 249
  - sort, 247
  - sparse array, 248
- object, 195-204
- Person, 204-210, 224
- person database, 221-226
- struct, 196
- typedef, 196
- Vector, 196

- Structures within structures, 211-213
- Subset sum, 270
  - multiple-threads solution, 275-279
  - sequential solution, 272-275
- Subset sum, 270-279
- SubsetSum function, 274
- Substrings, counting, 74-76
- Sudoku game, 322-323, 336
  - design decisions, 333-335
  - implementing the solution, 325-333
  - network communication, 335-336
    - client, 339-341
    - server, 336-339
  - recursive solution, 323-325
- SVN (subversion), 123
- swap function, 33-35, 38-40, 49-53, 91
- Symbol, 8
- Synchronization, 282

### T
- TCP, see Transmission Control Protocol
- Terminating condition, 150
- Test case generator, 366-367
- Test cases, generating, 62
- Test coverage, 65-67
- Test-driven development, 29
- Test suite, 290
- Third column, keeping, 6
- Thread, 268-288
  - Amdahl's law, 285
  - limits of, 288
  - speedup vs. efficiency, 286-287
  - understanding, 287
  - atomic operation, 282
  - critical section, 283
  - interleave, 279
  - interleaving the execution of, 279-282
  - mutex, 283
  - lock, 283
  - unlock, 283
  - mutually exclusive lock, 283
- POSIX threads, 269-270
- pthreadattr_t, 269
- pthread_create, 269
- pthread_t, 269
- shared memory, 279
- subset sum, 270
  - multiple-threads solution, 275-279
  - sequential solution, 272-275
- synchronization, 282-285
- time interval, 268, 281
- Tools, 395
- Totally ordered, 257
- Tower of Hanoi, 142-143, 152-154
- Trace recursive function calls, 168-170
- Transmissibility, 94, 257
- Transmission Control Protocol (TCP), 335-336
- TCP/IP, 335
- Tree_savelper function, 375
- Trends in programming languages, 121-122
- Two-dimensional arrays in C, 82-85
- Type, 40
- Type cast, 47, 95
- Type errors, 40-41
- Type mistakes, 28
- Type rules, 44

### U
- uname, 337
- Uninitialized variables, 28
- Unit test, 27, 28, 289
  - arithmetic operations, 297-300
  - Google test framework, 289-292
  - rational numbers, 292-294
  - testing, 303-308
  - using, 300-303
  - Rational object, creating, 295-297
  - testing strategies, 308-309

### V
- VA, see Value address
- valgrind, 93, 236
- Value, 8, 34-35
  - and addresses, 8-9
- Value address (VA), 14-15, 18
- Variable, 8
  - global, 14
  - local, 14
- Variable-length code, 356
- Version control, 27, 123
  - git and github.com, 123-124
  - using, 131-135
  - github, creating a repository on, 124-128
  - sample repository, 128-131
- vi, 3
- vim, 3
- Visibility, 17-19
- void, 15
- void *, 94, 269
- Volatile storage, 8

### W
- We Enjoy Typing (WET), 25
- WET, see We Enjoy Typing
- Word, counting the occurrences of, 114-115
- writeBit function, 376
- writeByte function, 376
- write function, 341
- Writing to files, 104-106
- Wrong array indexes, 28

## Epilogue: The Computer Engineer as Tool-User

James C. Davis, PhD

If you've made it this far, congratulations! You now have a reasonable command of C programming, and are ready to apply it in advanced courses and in the workplace. You were also introduced to many software engineering tools that can be applied to C programming and in other software contexts. The purpose of this epilogue is to help you integrate your understanding of the C programming language and the accompanying software tools, leading to a more robust understanding of software engineering.

### Engineering Tools

As tool users, humans are nearly unique in the animal kingdom. Humans have certainly developed the widest range of tools of all species. Engineers are no exception.

Engineers develop and use tools to make our work more efficient. Digging dirt with a stick is difficult—a shovel makes things go more quickly. If a large amount of dirt must be moved quickly, a more advanced tool can be employed, such as an excavator. Similarly, joining together two pieces of wood is difficult without tools. If a carpenter wants to do this more quickly, they may use a hammer and nails, or clamps and glue.

As we use tools, we must not give up our responsibility as engineers. There is an old saying that “Only bad craftspeople blame their tools”. Tools can make engineers more efficient, but tools can also introduce defects into engineered products. For example, if you are trying to join together two pieces of wood, you might glue them together. Yet suppose you are in Antarctica: the glue may fail in extreme cold. An engineer must understand the context in which the product will be used in order to decide which tools to use. Tools must be used properly; the engineer is responsible for the product regardless of the chosen tools.

Tools thus benefit engineers, but they also require engineers to take responsibility for using them properly. The Software Engineering Code of Ethics was published jointly by the two major professional societies for computing, the Association of Computing Machinery (ACM) and the Institute of Electrical and Electronics Engineers (IEEE). This code is focused on software products and software engineers. It makes no mention of the tools used to build a product. The responsibility for a high-quality product lies with the software engineering team that produces the product. The software engineers must select and use their tools skillfully, keeping costs low (better efficiency) while promoting high quality of the product (responsibility).

### Using Tools in Software Engineering, Efficiently and Responsibly

In the previous section, we argued that software engineers are tool-users, and that this interpretation carries with it the characteristics of *efficiency* and *responsibility*. We illustrate this viewpoint by examining some tools that might be used while performing different software engineering tasks.

### When Writing Software

As you completed the exercises in this book, you may have needed to refer to external resources to better understand the task or the errors you encountered. I think of these external resources as knowledge tools. For example, you might have referred to the Linux manual for bash or for some of the APIs you used, such as library calls (e.g., malloc and free) or system calls (e.g., open, read, write, and close^1). Alternatively, you might have sought a resource on the Internet and found a pertinent Question and Answer on a discussion forum such as Stack Overflow. These tools have different characteristics for efficiency and responsibility.

Reading a manual is slow going. On my MacBook, the programming manuals for open, read, write, and close^1 total 3,548 words, or a little over 7 single-spaced pages. I suppose it would take over 10 minutes to read all of them, even supposing they are simple and easy to digest (they are not!). Meanwhile, I find that many of my questions about reading and writing files can be answered in about 20 seconds on Stack Overflow. Clearly, Stack Overflow provides large efficiency gains.

Let us now consider responsibility. I have seen students complete entire programming assignments by dint of repeated recourse to Stack Overflow. They copy code to address each error, and the code compiles. But they end up with a Franken-solution that they don’t fully understand, and so when it doesn’t quite pass all of the test cases they struggle to debug and repair it. In contrast, students who study the manuals may take longer to finish the assignment, but they will make steady progress instead of having to make many revisions.

As engineers, we want both—we want our products to be efficient, and yet responsibly made. Tools such as Stack Overflow are valuable because they help us skip right to the part of a manual that is pertinent. I am not advising you to ignore that. But I do advise you to use Stack Overflow and similar knowledge resources responsibly. When I use Stack Overflow, I ask myself four questions:

- 1. “Do I have enough expertise to understand whether the advice is sound?” If I do, splendid. But if not, your time might be better spent developing your expertise.
- 2. “Will I be able to debug this code snippet when it breaks?” Most Stack Overflow posts need to be tailored to your context, and many have subtle errors because they are intended as illustrations. You should never take code from someone else without knowing how it works.
- 3. “How critical is it that I fully understand this problem and its solution?” In engineering work, some knowledge is critical and other knowledge is not. Most engineers don’t need a deep mastery of date-time formats or the RFC defining valid email addresses. Internet resources are a great way to find suitable code snippets for such tasks, which you can then bury within a friendly API in a utility library. But if you are working

[^1]: I typed “man 2 open | wc -w” to count the number of words
