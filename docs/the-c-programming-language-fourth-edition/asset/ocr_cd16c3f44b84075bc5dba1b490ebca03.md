```
void add_month(int n) {m+=n; }

// increment the Date's m

// ...

private:

int d, m, y;

};

inline void Date::add_month(int n) // add n months
{

m+=n; // increment the Date's m
}
```

This latter style is often used to keep class definitions simple and easy to read. It also provides a textual separation of a class's interface and implementation.

Obviously, I simplified the definition of Date::add_month; just adding n and hoping to hit a good date is too naive (§16.3.1).

# 16.2.9 Mutability

We can define a named object as a constant or as a variable. In other words, a name can refer to an object that holds an immutable or a mutable value. Since the precise terminology can be a bit clumsy, we end up referring to some variables as being constant or briefer still to const variables.

However odd that may sound to a native English speaker, the concept is useful and deeply embedded in the C++ type system. Systematic use of immutable objects leads to more comprehensible code, to more errors being found early, and sometimes to improved performance. In