```
    void user(Shape* p)
    {
        p->draw();        // invoke the appropriate draw()
        // ...
        delete p;         // invoke the appropriate destructor
    };
```

Had `Shape`'s destructor not been `virtual` that `delete` would have failed to invoke the appropriate derived class destructor (e.g., `Circle`). That failure would cause the resources owned by the deleted object (if any) to be leaked.

# ## 17.3 Class Object Initialization

This section discusses how to initialize objects of a class with and without constructors. It also shows how to define constructors to accept arbitrarily sized homogeneous initializer lists (such as `(1,2,3)` and `(1,2,3,4,5,6)`).

# ### 17.3.1 Initialization Without Constructors

We cannot define a constructor for a built-in type, yet we can initialize it with a value of suitable type. For example:

```
    int a {1};
    char* p {nullptr};
```

Similarly, we can initialize objects of a class for which we have not defined a constructor using

+   - memberwise initialization,
+   - copy initialization, or
+   - default initialization (without an initializer or with an empty initializer list).

For example:

```
    struct Work {
        string author;
        string name;
        int year;
    };

    Work s9 { "Beethoven",
              "Symphony No. 9 in D minor, Op. 125; Choral",
              1824
            };                       // memberwise initialization

    Work currently_playing { s9 };   // copy initialization
    Work none {};                    // default initialization
```

The three members of `currently_playing` are copies of those of `s9`.

The default initialization of using `{}` is defined as initialization of each member by `{}`. So, `none` is initialized to `{"", "", 0}`; that is `{"" , "" , 0}` (§17.3.3).