consider record structure types to be different from Cartesian product types. Indeed, most languages consider component names to be part of the type defined by a record structure. Thus,

```
struct IntCharReal{
    int j;
    char ch;
    double d;
};
```

can be considered different from the struct previously defined, even though they represent the same Cartesian product set.

Some languages have a purer form of record structure type that is essentially identical to the Cartesian product, where they are often called tuples. For example, in ML, we define IntCharReal as:

```
type IntCharReal = int * char * real;
```

Note that here the asterisk takes the place of the ×, which is not a keyboard character. All values of this type are then written as tuples, such as (2,#"a",3.14) or (42,#"z",-1.1)" The projection functions are then written as #1, #2, and so forth (instead of the mathematical notation P1, P2, etc.), so that #3 (2,#"a",3.14) = 3.14.

A data type found in object-oriented languages that is related to structures is the class. Classes, however, include functions that act on the data in addition to the data components themselves, and these functions have special properties that were studied in Chapter 5 (such functions are called member functions or methods). In fact, in C++, a struct is really another kind of class, as was noted in that chapter. The class data type is closer to our second definition of data type, which includes functions that act on the data. We will explore how functions can be associated with data later in this chapter and in subsequent chapters.

# 8.3.2 Union

A second construction, the union of two types, is formed by taking the set theoretic union of their sets of values. Union types come in two varieties: discriminated unions and undiscriminated unions. A union is discriminated if a tag or discriminator is added to the union to distinguish which type the element is—that is, which set it came from. Discriminated unions are similar to disjoint unions in mathematics. Undiscriminated unions lack the tag, and assumptions must be made about the type of any particular value (in fact, the existence of undiscriminated unions in a language makes the type system unsafe, in the sense discussed in Section 8.2).

In C (and C++) the union type constructor constructs undiscriminated unions:

```
union IntOrReal{
    int i;
    double r;
};
```

Note that, as with structs, there are names for the different components (i and r). These are necessary because their use tells the translator which of the types the raw bits stored in the union should be

Characters in ML use double quotation marks preceded by a # sign.