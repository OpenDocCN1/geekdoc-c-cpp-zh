
## 16.2.10 Member Access

```cpp
{
m = 1;
// error : there is no m in scope
x.m = 1;
// OK
x->m = 1;
// error : x is not a pointer
px->m = 1;
// OK
px.m = 1;
// error : px is a pointer
}
```

Obviously, there is a bit of redundancy here: the compiler knows whether a name refers to an `X` or to an `X*`, so a single operator would have been sufficient. However, a programmer might be confused, so from the first days of C the rule has been to use separate operators.

From inside a class no operator is needed. For example:

```cpp
void X::f()
{
m = 1;
}
```

```cpp
// OK: "this->m = 1;" (§16.2.10)
}
```

That is, an unqualified member name acts as if it had been prefixed by `this->`. Note that a member function can refer to the name of a member before it has been declared:

```cpp
struct X {
int f() { return m; }
// fine: return this X's m
int m;
};
```

If we want to refer to a member in general, rather than to a member of a particular object, we qualify by the class name followed by `::`. For example:

### 16.2.11 Member Access

```cpp
struct S {
int m;
int f();
static int sm;
};
int X::f() { return m; }
// X's f
int X::sm {7};
// X's static member sm (§16.2.12)
int (S::**) pmf() {&S::f};
// X's member f
```

That last construct (a pointer to member) is fairly rare and esoteric; see §20.6. I mention it here just to emphasize the generality of the rule for `::`.

## 16.2.12 [static] Members

The convenience of a default value for `Date` was bought at the cost of a significant hidden problem.

Our `Date` class became dependent on the global variable `today`. This `Date` class can be used only in a context in which `today` is defined and correctly used by every piece of code. This is the kind of constraint that causes a class to be useless outside of the context in which it was first written. Users get too many unpleasant surprises trying to use such context-dependent classes, and maintenance becomes messy. Maybe “just one little global variable” isn’t too unmanageable, but that style leads to code that is useless except to its original programmer. It should be avoided.

Fortunately, we can get the convenience without the encumbrance of a publicly accessible global variable. A variable that is part of a class, yet is not part of an object of that class, is called a **static member**. There is exactly one copy of a static member instead of one copy per object, as for ordinary non-static members (§6.4.2). Similarly, a function that needs access to members of a class, yet doesn’t need to be invoked for a particular object, is called a **static member function**.

Here is a redesign that preserves the semantics of default constructor values for `Date` without the problems stemming from reliance on a global:

```cpp
class Date {
int d, m, y;
static Date default_date;
public:
Date(int dd=0, int mm=0, int yy=0);
// ...
static void set_default(int dd, int mm, int yy); // set default_date to Date(dd,mm,yy)
};
```

We can now define the `Date` constructor to use `default_date` like this:

```cpp
Date::Date(int dd, int mm, int yy)
{
d = dd ? dd : default_date.d;
m = mm ? mm : default_date.m;
y = yy ? yy : default_date.y;
// ... check that the Date is valid ...
}
```

Using `set_default()`, we can change the default date when appropriate. A static member can be referred to like any other member. In addition, a static member can be referred to without mentioning an object. Instead, its name is qualified by the name of its class. For example:

```cpp
void f()
{
    Date::set_default(4,5,1945); // call Date's static member set_default()
}
```

If used, a static member – a function or data member – must be defined somewhere. The keyword `static` is not repeated in the definition of a static member. For example:

```cpp
Date Date::default_date {16,12,1770};
// definition of Date::default_date

void Date::set_default(int d, int m, int y)
// definition of Date::set_default
{
    default_date = {d,m,y};
    // assign new value to default_date
}
```

Now, the default value is Beethoven's birth date – until someone decides otherwise.

Note that `Date{}` serves as a notation for the value of `Date::default_date`. For example:

```cpp
Date copy_of_default_date = Date{};

void f(Date);

void g()
{
f(Date{});
}
```

Consequently, we don’t need a separate function for reading the default date. Furthermore, where the target type is unambiguously a **`Date`**, plain `{}` is sufficient. For example:

```cpp
void f1(Date);
void f2(Date);
void f2(int);

void g()
{
f1({}); // OK: equivalent to f1(Date {})
f2({}); // error : ambiguous: f2(int) or f2(Date)?
f2(Date{}); // OK
}
```

In multi-threaded code, **static** data members require some kind of locking or access discipline to avoid race conditions (§5.3.4, §41.2.4). Since multi-threading is now very common, it is unfortunate that use of **static** data members was quite popular in older code. Older code tends to use **static** members in ways that imply race conditions.

## 16.2.13 Member Types

Types and type aliases can be members of a class. For example:

```cpp
template<typename T>
class Tree {
using value_type = T;
// member alias
enum Policy { rb, splay, treaps };
// member enum
class Node {
// member class
Node* right;
Node* left;
value_type value;
public:
void f(Tree*);
};
Node* top;
public:
void g(const T&);
// ...
};
```

A member class (often called a nested class) can refer to types and static members of its enclosing class. It can only refer to non-static members when it is given an object of the enclosing class to refer to. To avoid getting into the intricacies of binary trees, I use purely technical “f() and g()”-style examples.

A nested class has access to members of its enclosing class, even to private members (just as a member function has), but has no notion of a current object of the enclosing class. For example:

```cpp
template<typename T>
void Tree::Node::f(Tree* p)
{
	top = right;

	// error : no object of type Tree specified

	p->top = right;

	// OK

	value_type v = left->value; // OK: value_type is not associated with an object
}
```

A class does not have any special access rights to the members of its nested class. For example:

```cpp
template<typename T>
void Tree::g(Tree::Node* p)
{
	value_type val = right->value; // error : no object of type Tree::Node
	value_type v = p->right->value; // error : Node::right is private
	p->f(this); // OK
}
```

Member classes are more a notational convenience than a feature of fundamental importance. On the other hand, member aliases are important as the basis of generic programming techniques relying on associated types (§28.2.4, §33.1.3). Member enums are often an alternative to `enum class` when it comes to avoiding polluting an enclosing scope with the names of enumerators (§8.4.1).

# 470 Classes
# Chapter 16
# 16.3 Concrete Classes

The previous section discussed bits and pieces of the design of a `Date` class in the context of introducing the basic language features for defining classes. Here, I reverse the emphasis and discuss the design of a simple and efficient `Date` class and show how the language features support this design.

Small, heavily used abstractions are common in many applications. Examples are Latin characters, Chinese characters, integers, floating-point numbers, complex numbers, points, pointers, coordinates, transforms, (pointer,offset) pairs, dates, times, ranges, links, associations, nodes, (value,unit) pairs, disk locations, source code locations, currency values, lines, rectangles, scaled fixed-point numbers, numbers with fractions, character strings, vectors, and arrays. Every application uses several of these. Often, a few of these simple concrete types are used heavily. A typical application uses a few directly and many more indirectly from libraries.

C++ directly supports a few of these abstractions as built-in types. However, most are not, and cannot be, directly supported by the language
