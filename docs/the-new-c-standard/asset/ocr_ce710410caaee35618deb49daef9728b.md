> > The storage duration is determined by the construct used to create the object and is one of the following:
> >
> > - static storage duration
> > - automatic storage duration
> > - dynamic storage duration

The C++ term *dynamic storage* is commonly used to describe the term *allocated storage*, which was introduced in C99.

# ### Common Implementations

Objects having particular storage durations are usually held in different areas of the host address space. The amount of static storage duration is known at program startup, while the amounts of automatic and allocated storage varies during program execution. The most commonly seen division of available storage is to the two variable-size storage durations growing toward each other. Objects having static storage duration are often located at the lowest address rather than the highest. This design decision may make it possible to access these objects with a single instruction using a register + offset addressing mode (provided one is available).

A few implementations do not have separate stack and heap areas. They allocate stack space on the heap, on an as-needed basis. This usage is particularly common in realtime, multiprocess environments, without hardware memory management support to map logical addresses to different physical addresses. The term *cactus stacks* is sometimes used.

Some processors (usually those targeted at embedded systems[^622]) support a variety of different kinds of addressable storage. This storage may be disjoint in that two storage locations can have the same address, accesses to them being disambiguated either by the instruction used or a flag specifying the currently active storage bank. Optimally allocating declared objects to these storage areas is an active research topic.[^64, 1275] One implementation[^64] distributes the stack over several storage banks.

# ### Coding Guidelines

In resource-constrained environments there can be space and efficiency issues associated with the different kinds of storage durations. These are discussed for each of the storage durations later.

The term *allocated storage* is not commonly used by developers (in the sense of being a noun). The use of the word *allocated* as an adjective is commonly heard. The terms *dynamically allocated* or *allocated on the heap* are commonly used to denote this kind of storage duration. There does not seem to be any worthwhile benefit in trying to educate developers to use the technically correct term in this case.

![](bbox=[0.38, 0.74, 0.67, 0.89])

**Figure 449.1:** The location of the stack invariably depends on the effect of a processor's pop/push instructions (if they exist). The heap usually goes at the opposite end of available storage. The program image may, or may not, exist in the same address space.