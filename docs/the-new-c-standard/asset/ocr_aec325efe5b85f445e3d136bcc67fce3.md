# Common Implementations

The standard provides a set of requirements that an implementation must honor for an object with a given qualified type. The extent to which a particular translator makes additional use of the information provided varies.

Table 555.1: Occurrence of type qualifiers on the outermost type of declarations occurring in various contexts (as a percentage of all type qualifiers on the outermost type in these declarations). Based on the translated form of this book's benchmark programs.

+   556 The qualified or unqualified versions of a type are distinct types that belong to the same type category and have the same representation and alignment requirements.[39]

# Commentary

Qualifiers apply to objects whose declarations include them. They do not play any part in the interpretation of a value provided by a type, but they participate in the type compatibility rules.

# Other Languages

This statement can usually be applied to qualifiers defined in other languages.

# Common Implementations

Objects declared using a qualified type may have the same representation and alignment requirements, but there are no requirements specifying where they might be allocated in storage. Some implementations chose to allocate differently qualified objects in different areas of storage. For instance, const-qualified objects may be placed in read-only storage; volatile-qualified objects may be mapped to special areas of storage associated with I/O ports.

+   557 A derived type is not qualified by the qualifiers (if any) of the type from which it is derived.

# Commentary

For instance, a type denoting a const-qualified char does not also result in a pointer to it to also being const-qualified, although the pointed-to type retains its const qualifier.

A structure type containing a member having a qualifier type does not result in that type also being so qualified. However, an object declared to have such a structure type will share many of the properties associated with objects having the member's qualified type when treated as a whole. For instance, the presence of a member having a const-qualified type, in a structure type, prevents an object declared using it from appearing as the left operand of an assignment operator. However, the fact that one member has a const-qualified type does not affect the qualification of any other members of the same structure type.

# Other Languages

This specification usually applies to other languages that support some form of type qualifiers, or modifiers.

# Coding Guidelines

Inexperienced developers sometimes have problems distinguishing between constant pointers to types and pointers to constant types. Even the more experienced developer might be a little confused over the following being conforming:

```
1  void f(int * const a[])
2  {
3     a++; /* Type of a is pointer to constant pointer to int. */
4  }
```