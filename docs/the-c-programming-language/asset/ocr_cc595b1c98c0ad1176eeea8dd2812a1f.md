A popular and efficient implementation of the notion of derived classes has an object of the derived class represented as an object of the base class, with the information belonging specifically to the derived class added at the end. For example:

![](bbox=[0.18, 0.185, 0.78, 0.275])

No memory overhead is implied by deriving a class. The space required is just the space required by the members.

Deriving **Manager** from **Employee** in this way makes **Manager** a subtype of **Employee**, so that a **Manager** can be used wherever an **Employee** is acceptable. For example, we can now create a list of **Employees**, some of whom are **Managers**:

```
```cpp
void f(Manager m1, Employee e1)
{
    list<Employee*> elist (&m1,&e1);
    // ...
}
```
```

A **Manager** is (also) an **Employee**, so a `Manager*` can be used as an `Employee*`. Similarly, a `Manager&` can be used as an `Employee&`. However, an **Employee** is not necessarily a **Manager**, so an `Employee*` cannot be used as a `Manager*`. In general, if a class **Derived** has a public base class (§20.5) **Base**, then a `Derived*` can be assigned to a variable of type `Base*` without the use of explicit type conversion. The opposite conversion, from `Base*` to `Derived*`, must be explicit. For example:

```
```cpp
void g(Manager mm, Employee ee)
{
    Employee* pe = &mm;          // Ok: every Manager is an Employee
    Manager* pm = &ee;           // error: not every Employee is a Manager

    pm->level = 2;               // disaster: ee doesn't have a level

    pm = static_cast<Manager*>(pe);  // brute force: works because pe points
                                     // to the Manager mm

    pm->level = 2;               // fine: pm points to the Manager mm that has a level
}
```
```

In other words, an object of a derived class can be treated as an object of its base class when manipulated through pointers and references. The opposite is not true. The use of **static_cast** and **dynamic_cast** is discussed in §22.2.