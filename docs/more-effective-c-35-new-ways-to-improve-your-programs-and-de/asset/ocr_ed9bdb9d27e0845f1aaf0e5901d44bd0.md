Even if you provide an implicit conversion operator to go from a smart pointer to the dumb pointer it's built on, your smart pointer will never be truly interchangeable with the dumb pointer. That's because the conversion from a smart pointer to a dumb pointer is a user-defined conversion, and compilers are forbidden from applying more than one such conversion at a time. For example, suppose you have a class representing all the clients who have accessed a particular tuple:

```
```cpp
class TupleAccessors {
public:
  TupleAccessors(const Tuple* pt); // pt identifies the
                                   // tuple whose accessors
  ...;                             // we care about
};
```
```

As usual, TupleAccessors' single-argument constructor also acts as a type-conversion operator from Tuple* to TupleAccessors (see Item 5). Now consider a function for merging the information in two TupleAccessors objects:

```
```cpp
TupleAccessors merge(const TupleAccessors& ta1,
                     const TupleAccessors& ta2);
```
```

Because a Tuple* may be implicitly converted to a TupleAccessors, calling merge with two dumb Tuple* pointers is fine:

```
```cpp
Tuple *pt1, *pt2;

...

merge(pt1, pt2); // fine, both pointers are converted
                 // to TupleAccessors objects
```
```

The corresponding call with smart DBPtr<Tuple> pointers, however, fails to compile:

```
```cpp
DBPtr<Tuple> pt1, pt2;

...

merge(pt1, pt2); // error! No way to convert pt1 and
                 // pt2 to TupleAccessors objects
```
```

That's because a conversion from DBPtr<Tuple> to TupleAccessors calls for two user-defined conversions (one from DBPtr<Tuple> to Tuple* and one from Tuple* to TupleAccessors), and such sequences of conversions are prohibited by the language.

Smart pointer classes that provide an implicit conversion to a dumb pointer open the door to a particularly nasty bug. Consider this code:

```
```cpp
DBPtr<Tuple> pt = new Tuple;

...

delete pt;
```
```