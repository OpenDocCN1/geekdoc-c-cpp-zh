# 10.4.1 Virtual and Nonvirtual Methods

In Simula, C++, and C#, which use static method binding by default, the programmer can specify that particular methods should use dynamic binding by labeling them as virtual. Calls to virtual methods are dispatched to the appropriate implementation at run time, based on the class of the object, rather than the type of the reference. In C++ and C#, the keyword virtual prefixes the subroutine declaration.

# EXAMPLE 10.40 Virtual methods in C++ and C#

```
class person {
public:
    virtual void print_mailing_label();
    ...
}
```

Ada 95 adopts a different approach. Rather than associate dynamic dispatch with particular methods, the Ada 95 programmer associates it with certain references. In our mailing label example, a formal parameter or an access variable (pointer) can be declared to be of the class-wide type person'Class, in which case all calls to all methods of that parameter or variable will be dispatched based on the class of the object to which it refers:

# EXAMPLE 10.41 Class-wide types in Ada 95

```
type person is tagged record ...
type student is new person with ...
type professor is new person with ...
procedure print_mailing_label(r : person) is ...
procedure print_mailing_label(s : student) is ...
procedure print_mailing_label(p : professor) is ...
procedure print_appropriate_label(r : person'Class) is
begin
    print_mailing_label(r);
    -- calls appropriate overloaded version, depending
    -- on type of r at run time
end print_appropriate_label;
```

# 10.4.2 Abstract Classes

In most object-oriented languages it is possible to omit the body of a virtual method in a base class. In Java and C#, one does so by labeling both the class and the missing method as abstract:

# EXAMPLE 10.42 Abstract methods in Java and C#

5 C++ also uses the virtual keyword in certain circumstances to prefix the name of a base class in the header of the declaration of a derived class. This usage supports the very different purpose of shared multiple inheritance, which we will consider in Section C-10.6.3.