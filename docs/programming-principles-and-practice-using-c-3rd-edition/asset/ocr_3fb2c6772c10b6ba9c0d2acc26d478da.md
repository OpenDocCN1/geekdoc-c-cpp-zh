```
struct Customer {
    string name;
    vector<string> addresses;
    // ...
};

void some_fct()
{
    Customer fred {"Fred", {"17 Oak St.", "232 Rock Ave."}};
    // ... use fred ...
}
```

When we exit some_fct(), so that fred goes out of scope, fred is destroyed; that is, the destructors for name and addresses are called. This is obviously necessary for destructors to be useful and is sometimes expressed as “The compiler generated a destructor for Customer, which calls the members’ destructors.” That is indeed often how the obvious and necessary guarantee that destructors are called is implemented. A generated destructor is often called the default destructor.

The destructors for members – and for bases (§12.3) – are implicitly called from a derived class destructor (whether user-defined or generated). Basically, all the rules add up to: “Destructors are called when the object is destroyed” by going out of scope, by delete, etc.).

# 15.5.2 Virtual destructors

Destructors are conceptually simple but are the foundation for many of the most effective C++ programming techniques. The basic idea is simple:

+   - Whatever resources a class object needs to function, it acquires it in a constructor.
+   - During the object’s lifetime it may release resources and acquire new ones.
+   - At the end of the object’s lifetime, the destructor releases every resource still owned by the object.

The matched constructor/destructor pair handling free-store memory for vector is the archetypical example. We’ll get back to that idea with more examples in §18.4. Here, we will examine an important application that comes from the use of free-store and class hierarchies in combination.

Consider a use of Shape and Text from §12.2 and §11.8:

```
Shape* fct()
{
    Text tt {Point{200,200},"Anya"};        // local Text variable
    // ...
    return new Text{Point{100,100},"Courtney"};  // Text object on the free store
}

void user()
{
    Shape* q = fct();
    // ... use the Shape without caring exactly which kind of shape it is ...
    delete q;
}
```