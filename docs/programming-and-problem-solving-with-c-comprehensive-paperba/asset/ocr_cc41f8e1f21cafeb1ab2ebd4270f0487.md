+   10.3.1 Simple data types are the building blocks of what? (p. 477)
+   10.3.2 What are the four structured types in C++? (p. 477)

# 10.4 Records (Structs)

Record (struct, in C++)
A structured data type with a fixed number of components that are accessed by name. The components may be heterogeneous (of different types).
Field (member, in C++)
A component of a record.

In computer science, a record is a heterogeneous structured data type. By heterogeneous, we mean that the individual components of a record can be of different data types. Each component of a record is called a field of the record, and each field is given a name called the field name. C++ uses its own terminology with records. A record is a structure called a struct, the fields of a record are called members of the struct, and each member has a member name.
In C++, record data types are most commonly declared according to the following syntax:

```
struct TypeName
{
 MemberList
};
```

where TypeName is an identifier giving a name to the data type, and MemberList is defined as

```
DataType MemberName ;
DataType MemberName ;
|
```

The reserved word struct is an abbreviation for structure. Because the word structure has many other meanings in computer science, we'll use struct or record to avoid any possible confusion about what we are referring to.
You probably recognize the syntax of a member list as being nearly identical to a series of variable declarations. Be careful: A struct declaration is a type declaration, and we still must declare variables of this type for any memory locations to be associated with the member names. Let's look at an example that groups together the parts of a mailing address:

```
// Type declaration
struct MailingAddress
{
 string street;
 string city;
 string state;
 int zipcode;
};
```

1. Technically, a C++ struct type is almost identical to the class type that we introduce in Chapter 12. However, in C a struct has the properties of a record, and most C++ programmers continue to use the struct in its traditional role of directly representing a record. In this book we retain this standard practice.