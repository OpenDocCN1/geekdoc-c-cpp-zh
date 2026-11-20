```
cout << endl;
return 0;
}
```

code snippet Ex9_11.cpp

# How It Works

You have the three-level class hierarchy shown in Figure 9-5 with CContainer as an abstract base class because it contains the pure virtual function, Volume(). The main() function now calls the ShowVolume() function three times using the same pointer to the base class, but with the pointer containing the address of an object of a different class type each time. Because ShowVolume() is not defined in either CCan or CGlassBox, the inherited version is called in each instance. A separate branch from the base CContainer class defines the derived class CCan so CCan inherits ShowVolume() from CContainer and CGlassBox inherits the function from CBox.

The example produces this output:

```
CBox usable volume is 24
Volume is 45.9458
CBox usable volume is 20.4
```

The output shows that one of the three different versions of the function Volume() is selected for execution according to the type of object involved.

Note that you must delete the CBox object from the free store before you assign another address value to the pointer. If you don't do this, you won't be able to clean up the free store, because you would have no record of the address of the original object. This is an easy mistake to make when reassigning pointers and using the free store.

# Virtual Destructors

One problem that arises when dealing with objects of derived classes using a pointer to the base class is that the correct destructor may not be called. You can see this effect by modifying the last example.

# TRY IT OUT Calling the Wrong Destructor

You just need to add a public destructor to each of the classes in the example that outputs a message so that you can track which destructor is called when the objects are destroyed. The destructor for the CContainer class in the Container.h file for this example is:

```
// Destructor
~CContainer()
{
    cout << "CContainer destructor called" << endl;
}
```

The destructor for the CCan class in Can.h in the example is: