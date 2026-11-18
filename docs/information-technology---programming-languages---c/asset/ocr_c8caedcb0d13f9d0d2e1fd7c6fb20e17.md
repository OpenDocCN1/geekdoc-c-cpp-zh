the identifier is looked up according to 3.4.1 but ignoring any non-type names that have been declared. If the elaborated-type-specifier is introduced by the enum keyword and this lookup does not find a previously declared type-name, the elaborated-type-specifier is ill-formed. If the elaborated-type-specifier is introduced by the class-key and this lookup does not find a previously declared type-name, or if the elaborated-type-specifier appears in a declaration with the form:

```
class-key attribute-specifier-seq_opt identifier ;
```

the elaborated-type-specifier is a declaration that introduces the class-name as described in 3.3.2.

3 If the elaborated-type-specifier has a nested-name-specifier, qualified name lookup is performed, as described in 3.4.3, but ignoring any non-type names that have been declared. If the name lookup does not find a previously declared type-name, the elaborated-type-specifier is ill-formed. [Example:

```
struct Node {
  struct Node* Next;    // OK: Refers to Node at global scope
  struct Data* Data;    // OK: Declares type Data
                      // at global scope and member Data
};

struct Data {
  struct Node* Node;    // OK: Refers to Node at global scope
  friend struct ::Glob; // error: Glob is not declared
                        // cannot introduce a qualified type (7.1.6.3)
  friend struct Glob;   // OK: Refers to (as yet) undeclared Glob
                      // at global scope.
/* ... */ 
};

struct Base {
  struct Data;          // OK: Declares nested Data
  struct ::Data* thatData; // OK: Refers to ::Data
  struct Base::Data*    // OK: Refers to nested Data
  friend class ::Data;  // OK: global Data is a friend
  friend class Data;    // OK: nested Data is a friend
  struct Data { /* ... */ }; // Defines nested Data
};

struct Data;            // OK: Redeclares Data at global scope
struct ::Data;          // error: cannot introduce a qualified type (7.1.6.3)
struct Base::Data;      // error: cannot introduce a qualified type (7.1.6.3)
struct Base::Datum;     // error: Datum undefined
struct Base::Data* pbase; // OK: refers to nested Data
— end example ]
```

# 3.4.5 Class member access [basic.lookup.classref]

1 In a class member access expression (5.2.5), if the . -> token is immediately followed by an identifier followed by a <, the identifier must be looked up to determine whether the < is the beginning of a template argument list (14.2) or a less-than operator. The identifier is first looked up in the class of the object expression. If the identifier is not found, it is then looked up in the context of the entire postfix-expression and shall name a class template.

2 If the id-expression in a class member access (5.2.5) is an unqualified-id, and the type of the object expression is of a class type C, the unqualified-id is looked up in the scope of class C. For a pseudo-destructor call (5.2.4),

§ 3.4.5