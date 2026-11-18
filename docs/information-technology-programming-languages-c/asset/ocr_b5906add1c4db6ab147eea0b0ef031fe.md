# 17.5.6.2 Partial ordering of function templates [temp.func.order]

1 If a function template is overloaded, the use of a function template specialization might be ambiguous because template argument deduction (17.8.2) may associate the function template specialization with more than one function template declaration. Partial ordering of overloaded function template declarations is used in the following contexts to select the function template to which a function template specialization refers:

+   (1.1) — during overload resolution for a call to a function template specialization (16.3.3);
+   (1.2) — when the address of a function template specialization is taken;
+   (1.3) — when a placement operator delete that is a function template specialization is selected to match a placement operator new (6.7.4.2, 8.3.4);
+   (1.4) — when a friend function declaration (17.5.4), an explicit instantiation (17.7.2) or an explicit specialization (17.7.3) refers to a function template specialization.

2 Partial ordering selects which of two function templates is more specialized than the other by transforming each template in turn (see next paragraph) and performing template argument deduction using the function type. The deduction process determines whether one of the templates is more specialized than the other. If so, the more specialized template is the one chosen by the partial ordering process.

3 To produce the transformed template, for each type, non-type, or template template parameter (including template parameter packs (17.5.3) thereof) synthesize a unique type, value, or class template respectively and substitute it for each occurrence of that parameter in the function type of the template. [Note: The type replacing the placeholder in the type of the value synthesized for a non-type template parameter is also a unique synthesized type. — end note] If only one of the function templates M is a non-static member of some class A, M is considered to have a new first parameter inserted in its function parameter list. Given cv as the cv-qualifiers of M (if any), the new parameter is of type “value reference to cv A” if the optional ref-qualifier of M is && or if M has no ref-qualifier and the first parameter of the other template has value reference type. Otherwise, the new parameter is of type “value reference to cv A”. [Note: This allows a non-static member to be ordered with respect to a non-member function and for the results to be equivalent to the ordering of two equivalent non-members. — end note] [Example:

```
```cpp
struct A { };
template<class T> struct B {
template<class R> int operator*(R&&); // #1
};
template<class T, class R> int operator*(T&, R&); // #2
// The declaration of B::operator* is transformed into the equivalent of
// template<class R> int operator*(B<>&, R&); // #1a
int main() {
  A a;
  B<> b;
  b * a; // calls #1a
}
[end example]```
```

4 Using the transformed function template's function type, perform type deduction against the other template as described in 17.8.2.4.
[Example:

```
```cpp
template<class T> struct A (); );
```
```