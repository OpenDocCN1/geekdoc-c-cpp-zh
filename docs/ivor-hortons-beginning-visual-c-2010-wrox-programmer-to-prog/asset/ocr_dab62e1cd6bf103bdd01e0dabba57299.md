```
public:
    initonly static int inchesPerFoot = 12;    // Static initonly field

    // Constructor
    Height(int ft, int ins) :
    {
        feet(ft), inches(ins)    // Initialize fields
    }
};
```

Now, the inchesPerFoot field is static, and it has its value specified in the declaration rather than in the constructor initializer list. Indeed, you are not permitted to set values for static fields of any kind in the constructor. If you think about it, this makes sense because static fields are shared among all objects of the class, and therefore, setting values for such fields each time a constructor is called would conflict with this notion.

You now seem to be back with initonly fields only being initialized at compile time, where literal fields could do the job anyway; however, you have another way to initialize static initonly fields at runtime — through a static constructor.

# Static Constructors

A static constructor is a constructor that you declare using the static keyword and that you use to initialize static fields and static initonly fields. A static constructor has no parameters and cannot have an initializer list. A static constructor is always private, regardless of whether or not you put it in a public section of the class. You can define a static constructor for value classes and for reference classes. You cannot call a static constructor directly — it will be called automatically prior to the execution of a normal constructor. Any static fields that have initial values specified in their declarations will be initialized prior to the execution of the static constructor. Here’s how you could initialize the initonly field in the Length class using a static constructor:

```
value class Height
{
private:
    int feet;
    int inches;

    // Static constructor
    static Height() { inchesPerFoot = 12; }

public:
    initonly static int inchesPerFoot;    // Static initonly field

    // Constructor
    Height(int ft, int ins) :
    {
        feet(ft), inches(ins)    // Initialize fields
    }
};
```

This example of using a static constructor has no particular advantage over explicit initialization of inchesPerFoot, but bear in mind that the big difference is that the initialization is now occurring at runtime and the value could be acquired from an external source.