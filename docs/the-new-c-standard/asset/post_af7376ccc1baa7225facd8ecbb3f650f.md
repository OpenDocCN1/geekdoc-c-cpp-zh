
integer size of 16 bits. The extent to which a large number of programs will need to be ported from a 32-bit environment to these hosts is unknown.

The processors used in freestanding environments vary enormously in their support for different sized integer types. On some, support for a 16-bit int (the minimum standard requirement) does not come naturally. At the time of this writing a large amount of the software written for these processors does not get ported to other processors, it is device-specific (as much driven by the characteristics of the application as by the cost of changing processors). But developer organizations do want to reuse code if possible— it can reduce time to market (but not always total cost). In this development environment, where the size of the type int is likely to vary, there are obvious benefits in a guideline recommendation to use a typedef name.

The guideline recommendation dealing with using a single integer type specifies the use of the type int.

![](img/6ea6e31db55f4232776e312caa41a33e_490_0.png)

![](img/6ea6e31db55f4232776e312caa41a33e_490_1.png)

## 486

For each of the signed integer types, there is a corresponding (but different) unsigned integer type (designated with the keyword unsigned) that uses the same amount of storage (including sign information) and has the same alignment requirements:

### Commentary

This is another case of C providing a construct that mirrors a data type, and associated operations, commonly found in hardware processors. The unsigned integer types can generally represent positive values twice as great as their corresponding signed counterparts.

### Other Languages

Few languages support unsigned integer types. Modula-2 uses the term cardinal to denote its unsigned integer type. Support for what were called modular types was added to Ada 95.

### Coding Guidelines

The mixing of operands having unsigned and signed integer type in an expression is a common cause of unexpected program behavior. Developers overlook the effects of performing the integer promotions clauses, and usual arithmetic conversions, or are simply unaware that the operands have different signedness. This issue is also discussed elsewhere.

![](img/6ea6e31db55f4232776e312caa41a33e_490_2.png)

Following the guideline recommendation that only the type int be used implies that no objects having an unsigned type are declared. Does a deviation from this guideline recommendation have a worthwhile benefit? Measurements show (see Table 486.1) that unsigned types are much more common in embedded software than signed types. The fact that some languages do not have an unsigned type might be more of an indication of the applications written using them than that programs do not need to use such a type. The following are several ways of thinking about unsigned types in relation to signed types:

- Signed types are the natural type to use and any use of unsigned types needs to be justified. In many programs the range of values manipulated is well within the representable range of the integer types used. The ability of signed types to represent negative values frees developers of the need to think about the possibility of having to handle negative values created as the intermediate step during the evaluation of an expression. The type int is the type to which narrower types are converted by the integer promotions. The type int is equivalent to the type signed int. Signed types appear to be the type of least effort (for developers).

- Unsigned types are the natural type to use and any usage of signed types needs to be justified. Most quantities that are counted or measured have positive values (mathematicians refused to acknowledge the existence of negative quantities for many centuries[137]). In many cases applications do not deal with negative quantities. Unsigned types appear to share the same positive quantity semantics as applications.

- Neither type is considered more natural to use than the other. There does not appear to be any situation where this would be the default position to take.

Using the type **unsigned int** only prevents signed/unsigned conversion issues from arising if it is the only type used. Objects declared using a type of less rank will be promoted to the type **int**.

All objects declared in a program shall have an unsigned type.

Developers often only consider the use of an unsigned type when the possible range of values being stored is not representable in the corresponding signed type. There may not be a signed type capable of representing the desired range of values (support for the type **long long** is new in C99), or use of this type may be considered to be *inefficient*. Whether signed/unsigned conversion issues are *minimized* by declaring all objects to have either a signed or unsigned type will have to be decided by the developer.

### Usage

Usage information on integer type specifiers is given elsewhere (see Table 178.1, which does not include uses of integer types specified via typedef names).

Table 486.1: Occurrence of objects having different width integer types (as a percentage of all integer types) for embedded source and the SPECint95 benchmark (separated by a forward slash, e.g., embedded/SPECint95). Adapted from Engblom.[398]

||8 bits|16 bits|32 bits|
|---|---|---|---|
|unsigned|70.8/1.3|14.0/0.4|2.1/4.9|
|signed|2.7/0.0|9.4/0.3|1.0/53.1|

A study by Engblom [398] compared the use of integer types in embedded source and SPECint95 (see Table 486.1). There are a number of possible reasons of Engblom’s results. Most of the difference is due to the use of the type **unsigned char**. There can be significant performance advantages in using this type (because of processor characteristics <host processors, introduction>). There is also the observation that measurements of physical quantities are usually positive quantities. Other reasons include the following:

- Developers writing for the desktop are not motivated to spend time tuning the sizes of scalar objects. (The fact that any storage saving from using a smaller type is insignificant and the instruction timings for the different types is often very similar if not identical is not the issue, because many developers believe there are performance differences.) There are often few resources (e.g., developers time, performance-monitoring tools) provided by management to motivate developers to think about performance issues in this environment.

- Processors used for embedded applications usually have instructions specifically designed to efficiently handle 8-bit data. Programs often have storage constraints when executing in such environments. There are real benefits to be had from being able to use an 8- or 16-bit data type. The technical case, showing that performance improvements are available, is visible to developers and their managers. The demands of the application can also require management to make the resources available to consider performance as the application is being designed, coded, and maintained.

It might be claimed that embedded applications are oriented to 8-bit data. The application requirements control the choice of processor, not the other way around. Hardware cost is important (designers worry over pennies, which add up when millions of units are to be manufactured). Processors that handle 8-bit data are usually cheaper to manufacture and the interfacing costs are lower (fewer wires to the outside world).

The type **_Bool** and the unsigned integer types that correspond to the standard signed integer types are the standard unsigned integer types.

### Commentary

This defines the term *standard unsigned integer type*.

The unsignedness of the type **_Bool** is unlikely to be visible to the developer. The usual arithmetic conversions will always promote objects having this type to the type **int**.

### C90

Support for the type _Bool is new in C99.

### C++

In C++ the type bool is classified as an integer type (3.9.1p6). However, it is a type distinct from the signed and unsigned integer types.

### Coding Guidelines

Although the type _Bool may, technically, be an integer type, there are benefits to treating it as a distinct type. However, there is a potential cost in doing so. Treating it as a distinct type reinforces the (technically incorrect) developer expectation that implementations will treat it as purely a boolean, having one of two values. If a value other than 0 or 1 (through use of a constructor exhibiting undefined behavior) is stored in such an object, implicit assumptions in a program may no longer hold. These coding guidelines assume that the benefits of treating the type _Bool as a distinct type significantly outweigh the potential costs. The fact that the type _Bool is classified as an unsigned integer type is not of any practical significance to coding guidelines.

## 488

The unsigned integer types that correspond to the extended signed integer types are the extended unsigned integer types.

### Commentary

This defines the term extended unsigned integer type. By definition any unsigned integer type that does not have a corresponding extended signed integer type is not an extended unsigned integer type.

### Common Implementations

The concept of extended integer types is still too new to be able to say anything about common implementations. The Motorola AltiVec implementation[988] supports the type pixel. This uses 16 bits to represent a display pixel (a 1/5/5/5 bit interpretation of the bits is used, and the type is treated like an unsigned short).

### Coding Guidelines

The use of extended unsigned integer types violates the guideline recommendation dealing with using extensions and using a single integer type. Such types are not usually provided by implementations. Support for them, by an implementation, implies customer demand. Given such demand is likely that they will be used, in some cases, by developers. Following coding guidelines is unlikely to take precedence in these cases, and nothing more is said about the issue.

## 489

The standard and extended unsigned integer types are collectively called unsigned integer types.30)

### Commentary

This defines the term unsigned integer types. It is common practice to use the term unsigned types to denote these types.

### C90

Explicitly including the extended signed integer types in the definition is new in C99.

## 490

7.13 Implementation-defined keywords shall have the form of an identifier reserved for any use as described in 7.1.3.

### Commentary

An implementation-defined keyword is an extension, however it is spelled. In specifying how new keywords are to be added to the language the Committee is recognizing that this is often done by translator vendors. By listing the identifier spellings that should be used, the Committee is also giving a warning to developers not to use them in their own declarations.
