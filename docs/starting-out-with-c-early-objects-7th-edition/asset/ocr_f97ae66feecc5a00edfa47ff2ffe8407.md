```
void set_advisor(Person* p) { advisor = p; }
Person* get_advisor() { return advisor; }
};
```

We assume that many different students may
have the same advisor. Having each student
object store a copy of the advisor data would lead
to unnecessary duplication, and would force us to
update each advisor object whenever the advisor
data is updated. Using a pointer to the advisor object stores a
pointer to the advisor to avoid these and other
problems.

The first part of the first line of the class
declaration specifies Student as the name of the class
being defined, and specifies the existing
class Person as its base class:

![](bbox=[0.1, 0.4, 0.4, 0.5])

The key word public that precedes the name of
the base class is the base class access
specification. It affects how the members of the
base class will be accessed by the member
functions of the derived class, and by code
outside of the two classes. We will discuss the
base class access specification in greater detail in
a later section.

A class can be used as the base class for more
than one derived class. In particular, a Faculty
class can also be derived from the Person class as
follows:

```
class Faculty : public Person
{
private:
    int discipline;
public:
    void set_discipline( int d ) { discipline = d; }
    int get_discipline( ) { return discipline; }
};
```