# Program 15-3 (continued)

```
// Print the names of the Person objects
for (int k = 0; k < people.size(); k++)
{
   cout << people[k]->getName() << endl;
}
return 0;
}
```

# Program Output

Dr. Indiana Jones
Thomas Cruise
James Stock
Professor Sharon Rock
Dr. Nicole EWeman

# Dynamic and Static Binding

The compiler is said to *bind* the name of a function when it selects the code that should be executed when the function name is invoked. In other words, the compiler binds the name to a function definition when the function is called.

*Static binding* happens at compile time and binds the name to a fixed function definition, which is then executed each time the name is invoked. For example, in Program 15-2, of the previous section, the compiler used static binding to bind `getName` in the statement

```
for (int k = 0; k < people.size() k++)
{
   cout << people[k]->getName() << endl;
}
```

to the definition of `getName` in the `Person` class.

In static binding, the compiler uses type information available at compile time. If the code is operating on objects of different classes within an inheritance hierarchy, the only type information available to the compiler will be the base class pointer type used to access all the objects. Consequently, static binding will always use the base class version of a member function.

In contrast, *dynamic binding* occurs at run time. Dynamic binding works only if the compiler can determine at run time the exact class that a subclass object belongs to. The compiler then uses this run-time type information to call the version of the function defined in that class. To make dynamic binding possible, the compiler stores run-time type information in every object of a class with a virtual function. Dynamic binding always uses the version of the member function in the actual class of the object, regardless of the class of the pointer used to access the object.

More information on dynamic binding and run-time type information can be found in Appendix K on the book's companion website.