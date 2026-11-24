The List class is similar to a generic data type in the sense that the list items can be of (almost) any data type. If we change the ItemType by changing the typedef statement, we can recompile the class without changing any of the algorithms in the member functions.

Generic data type A type for which the operations are defined but the data types of the items being manipulated are not. Class template A C++ language construct that allows the compiler to generate multiple versions of a class through the use of parameterized data types.

However, the List class as written has two serious limitations. First, once the class is compiled using, say, int as the ItemType, a client program's List objects can only be lists of ints. There is no way for the client to maintain lists of ints, lists of floats, and lists of chars, all within the same program. Second, a client program cannot specify or change the ItemType; a human must go into the file list.h with an editor and change it manually.

To make a class such as List a truly generic type, we need a language construct that allows ItemType to be a parameter to the class declaration. Fortunately, C++ provides such a construct: the class template.

# Defining a Class Template

In C++, a class template allows you to write a class definition with “blanks” left in the definition to be filled in by the calling code. Most often, the “blanks” to be filled in are the names of data types.

Here is the syntax for a class template:

```
ClassTemplate
 template < TemplateParamList >
 ClassDefinition
```

where ClassDefinition is an ordinary class definition. The full syntax description of TemplateParamList in C++ is quite complicated, and we simplify it for our purposes as follows. TemplateParamList is a sequence of one or more parameter declarations separated by commas, where each is defined as follows:

# TemplateParamDeclaration

```
TemplateParamDeclaration
 {
 class       Identifier
 typename
 }
```

Here is a class template for our List class, with the class name changed to GList:

```
template<class ItemType>
class GList
{
public:
    GList();
    // Action responsibilities
    void Insert(ItemType item);
```