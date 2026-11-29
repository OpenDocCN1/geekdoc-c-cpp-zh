
There is only one name space for tags even though three are possible.

### Commentary

The additional functionality, if three had been specified, would be to enable the same identifier spelling to be used after each of the three keywords. There is little to be gained from this and the possibility of much confusion.

### C++

There is no separate name space for tags in C++. They exist in the same name space as object/function/typedef ordinary identifiers.

### Common Implementations

Early translators allowed the **struct** and **union** keywords to be intermixed.

```
union Tag {
    int mem;
};

int main(void)
{
    struct Tag *ptr; /* Acceptable in K&R C. */
}
```

## 6.2.4 Storage durations of objects

An object has a **storage duration** that determines its lifetime.

### Commentary

Storage duration is a property unique to objects. In many cases it mirrors an object’s scope (not its visibility) and developers sometimes use the term *scope* when *lifetime* would have been the correct term to use.

### C++

> An object has a storage duration (3.7) which influences its lifetime (3.8).

In C++ the initialization and destruction of many objects is handled automatically and in an undefined order (exceptions can alter the lifetime of an object, compared to how it might appear in the visible source code). For these reasons an object’s storage duration does not fully determine its lifetime, it only influences it.

### Other Languages

Most languages include the concept of the lifetime for an object.

There are three storage durations: static, automatic, and allocated.

### Commentary

One of the uses of the overworked keyword **static** is to denote objects that have static storage duration (there are other ways of denoting this storage duration).

### C90

The term *allocated storage duration* did not appear in the C90 Standard. It was added by the response to DR #138.

### C++

> > The storage duration is determined by the construct used to create the object and is one of the following:
> >
> > - static storage duration
> > - automatic storage duration
> > - dynamic storage duration

The C++ term *dynamic storage* is commonly used to describe the term *allocated storage*, which was introduced in C99.

### Common Implementations

Objects having particular storage durations are usually held in different areas of the host address space. The amount of static storage duration is known at program startup, while the amounts of automatic and allocated storage varies during program execution. The most commonly seen division of available storage is to the two variable-size storage durations growing toward each other. Objects having static storage duration are often located at the lowest address rather than the highest. This design decision may make it possible to access these objects with a single instruction using a register + offset addressing mode (provided one is available).

A few implementations do not have separate stack and heap areas. They allocate stack space on the heap, on an as-needed basis. This usage is particularly common in realtime, multiprocess environments, without hardware memory management support to map logical addresses to different physical addresses. The term *cactus stacks* is sometimes used.

Some processors (usually those targeted at embedded systems[^622]) support a variety of different kinds of addressable storage. This storage may be disjoint in that two storage locations can have the same address, accesses to them being disambiguated either by the instruction used or a flag specifying the currently active storage bank. Optimally allocating declared objects to these storage areas is an active research topic.[^64, 1275] One implementation[^64] distributes the stack over several storage banks.

### Coding Guidelines

In resource-constrained environments there can be space and efficiency issues associated with the different kinds of storage durations. These are discussed for each of the storage durations later.

The term *allocated storage* is not commonly used by developers (in the sense of being a noun). The use of the word *allocated* as an adjective is commonly heard. The terms *dynamically allocated* or *allocated on the heap* are commonly used to denote this kind of storage duration. There does not seem to be any worthwhile benefit in trying to educate developers to use the technically correct term in this case.

![](img/6ea6e31db55f4232776e312caa41a33e_461_0.png)

**Figure 449.1:** The location of the stack invariably depends on the effect of a processor's pop/push instructions (if they exist). The heap usually goes at the opposite end of available storage. The program image may, or may not, exist in the same address space.

### Usage

In the translated form of this book's benchmark programs 37% of defined objects had static storage duration and 63% had automatic storage duration (objects with allocated storage duration were not included in this count).

Table 449.1: Total number of objects allocated (in thousands), the total amount of storage they occupy (in thousands of bytes), their average size (in bytes) and the high water mark of these values (also in thousands). Adapted from Detlefs, Doser and Zorn. [351]

| Program | Total Objects | Total Bytes | Average Size | Maximum Objects | Maximum Bytes |
| --- | --- | --- | --- | --- | --- |
| sis | 63,395 | 15,797,173 | 249.2 | 48.5 | 1,932.2 |
| perf | 1,694 | 34,089 | 21.3 | 2.3 | 116.4 |
| xfig | 25 | 1,852 | 72.7 | 19.8 | 1,129.3 |
| ghost | 924 | 89,782 | 97.2 | 26.5 | 2,129.0 |
| make | 23 | 539 | 23.0 | 10.4 | 208.1 |
| espresso | 1,675 | 107,062 | 63.9 | 4.4 | 280.1 |
| ptc | 103 | 2,386 | 23.2 | 102.7 | 2,385.8 |
| gawk | 1,704 | 67,559 | 39.6 | 1.6 | 41.0 |
| cfarc | 522 | 8,001 | 15.3 | 1.5 | 21.4 |

Allocated storage is described in 7.20.3.

### Commentary

Allocated storage is not implicitly handled by the implementation. It is controlled by calling library functions.

### Other Languages

In some languages handle allocated storage is part of the language, not the library. For instance, C++ contains the new operator (where the amount of storage to allocate is calculated by the translator, based on deducing the type of object required). Pascal also contains new, but calls it a required function.

The lifetime of an object is the portion of program execution during which storage is guaranteed to be reserved for it.

lifetime of object

### Commentary

This defines the term lifetime. The storage reserved for an object may exist outside of its guaranteed lifetime. However, this behavior is specific to an implementation and cannot be relied on in a program.

### C90

The term lifetime was used twice in the C90 Standard, but was not defined by it.

### C++

> The lifetime of an object is a runtime property of the object. The lifetime of an object of type T begins when: · · · The lifetime of an object of type T ends when:

The following implies that storage is allocated for an object during its lifetime:

> Storage duration is the property of an object that defines the minimum potential lifetime of the storage containing the object.

## 6.2.4 Storage durations of objects

### Common Implementations

An implementation may be able to deduce that it is only necessary to reserve storage for an object during a subset of the lifetime required by the standard. For instance, in the following example the accesses to the objects `loc_1` and `loc_2` occur in disjoint portions of program execution. This usage creates an optimization opportunity (having the two objects share the same storage during disjoint intervals of their lifetime).

```
void f(void)
{
 int loc_1,
 loc_2;
 /*
  * Portion of program execution that accesses loc_1, but not loc_2.
 */
 /*
  * Portion of program execution that accesses loc_2, but not loc_1.
 */
}
```

Reuse of storage is usually preceded by some event; for instance, a function return followed by a call to another function (for automatic storage duration, the storage used by the previous function is likely to be used by different objects in the newly called function). There are many possible algorithms<sup>[10, 19, 95, 982, 495, 1163, 1195]</sup> that an implementation can use to manage allocated storage and no firm prediction on reuse can be made about objects having this storage duration.

A study by Bowman, Ratliff, and Whalley<sup>[147]</sup> optimized the storage lifetimes of the static data used by 15 Unix utilities (using the same storage locations for objects accessed during different time intervals; they all had static storage duration). They were able to make an average saving of 7.4%. By overlaying data storage with instruction storage (the storage for instructions not being required after their last execution) they achieved an average storage saving of 22.8%.

The issue of where storage is allocated for objects is discussed elsewhere.

![](img/6ea6e31db55f4232776e312caa41a33e_463_0.png)

### Coding Guidelines

The lifetime of objects having static or automatic storage durations are easy to deduce from looking at the source code. The lifetime of allocated storage is rarely easy to deduce. Coding techniques to make it easier to demark the lifetime of allocated storage are outside the scope of this book (the Pascal `mark`/`release` functionality sometimes encouraged developers to develop algorithms to treat heap allocation in a stack-like fashion).

### Example

The following coding fault is regularly seen:

```
struct list *p;
/* ... */
free(p);
p = p->next;
```

> An object exists, has a constant address,<sup>26)</sup> and retains its last-stored value throughout its lifetime.<sup>28)</sup>

### Commentary

At first glance the phrase `constant address` appears to prevent a C implementation from using a garbage collector that moves objects in storage. But what is an address? An implementation could choose to represent object addresses as an index into an area of preallocated storage. This indexed element holds the real address in memory of the object's representation bits. The details of this extra indirection operation is dealt with by
