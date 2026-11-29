**C++**
Support for designators is new in C99 and they are not specified in the C++ Standard.

**Coding Guidelines**
The discussion on initialization list order is applicable here.

**EXAMPLE 13 Any member of a union can be initialized:**
`union { /* ... */ } u = { .any_member = 42 };`

**Commentary**
This form of initialization has the benefit that it is not dependent on the relative ordering of members within the union.

**C90**
Support for designators is new in C99.

**C++**
Support for designators is new in C99 and they are not specified in the C++ Standard.

**Forward references:** common definitions <stddef.h> (7.17).

# # 6.8 Statements and blocks

```
```
statement:
        labeled-statement
        compound-statement
        expression-statement
        selection-statement
        iteration-statement
        jump-statement
```
```

**Commentary**
A statement is the basic unit of executable code. The term _statement header_ is sometimes used to refer to the keyword (e.g., **if**, **for**) and the immediately following sequence of tokens between, and including, parentheses in a _selection-statement_ or _iteration-statement_.

**C++**
In C++ local declarations are classified as statements (6p1). They are called _declaration statements_ and their syntax nonterminal is _declaration-statement_.

**Other Languages**
Imperative languages use statements to specify a programs execution time control flow, while _functional_ languages use expressions. Other language families use fundamentally different building blocks, for instance Logic, or constraint-based languages specify relationships and a program _execution_ is an attempt to find values that meet these relationships.

**Common Implementations**
A number of implementations[44,485,525,1342] have added extensions that provide support for either concurrent execution of groups of statements, or parallel operations on arrays of values. These extensions tend to be very dependent on particular hardware implementations (whose architecture is usually driven by the kinds of problems they have been designed to solve) and no single model of concurrency, or parallel execution, has achieved a significant market share (compared to the others).