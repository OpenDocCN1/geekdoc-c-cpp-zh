# 20.3 Class Hierarchies

A derived class can itself be a base class. For example:

```
class Employee { /* ... */ };

class Manager : public Employee { /* ... */ };

class Director : public Manager { /* ... */ };
```

Such a set of related classes is traditionally called a _class hierarchy_. Such a hierarchy is most often a tree, but it can also be a more general graph structure. For example:

```
class Temporar y { /* ... */ };

class Assistant : public Employee { /* ... */ };

class Temp : public Temporar y, public Assistant { /* ... */ }; class Consultant : public Temporar y, public Manager { /* ... */ }; or
graphically:
```

+   - Temporar y
+   - Employee
+   - Assistant
+   - Manager
+   - Temp
+   - Consultant
+   - Director

Thus, as is explained in detail in §21.3, C++ can express a directed acyclic graph of classes.