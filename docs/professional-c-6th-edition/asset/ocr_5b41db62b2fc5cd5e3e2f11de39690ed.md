m_mutex data member) and initializes it with a call to the unique_lock's default constructor. The result is that the m_mutex data member is not locked! The compiler will give a warning, though, if the warning level is set high enough. Something along the lines of:

```
warning C4458: declaration of "m_mutex" hides class member
```

If you use uniform initialization syntax as follows, the compiler doesn't generate the "hiding class member" warning, but it also does not do what you want. The following creates a temporary lock on m_mutex, but since it's temporary, the lock is immediately released at the end of this statement.

```
unique_lock<mutex> { m_mutex };
```

Recently, some compilers actually do mark the unique_lock constructors with [[nodiscard]], just as I recommended with the file_RAII example. One such compiler is Visual C++ 2022. If you use such a compiler, the previous statement generates a warning about the fact that the return value of the constructor is discarded.

Additionally, you could make a typo in the name passed as argument, for example as follows:

```
unique_lock<mutex>(m);
```

Here you forgot to give a name for the lock, and you made a typo in the name of the argument. This code simply declares a local variable called m and initializes it with the default constructor of unique_lock. The compiler does not even generate a warning, unless maybe a warning that m is an unreferenced local variable. In this case, though, if you would use uniform initialization syntax as follows, then the compiler issues an error complaining about an undeclared identifier m:

```
unique_lock<mutex> { m };
```

> WARNING Make sure you always name your RAII instances! Additionally, I recommend not to include a default constructor in an RAII class. That avoids some of the issues discussed here.

# Double Dispatch

Double dispatch is a technique that adds an extra dimension to the concept of polymorphism. As described in Chapter 5, "Designing with Classes," polymorphism lets the program determine behavior based on types at run time. For example, you could have an Animal class with a move() member function. All Animals move, but they differ in terms of how they move. The move() member function is defined for every derived class of Animal so that the appropriate member function can be called, or can be dispatched to, for the appropriate animal at run time without knowing the type of the animal at compile time. Chapter 10 explains how to use virtual member functions to implement this run-time polymorphism.

Sometimes, however, you need a member function to behave according to the run-time type of two objects, instead of just one. For example, suppose you want to add a member function to the Animal class that returns true if the animal eats another animal, and false otherwise. The decision is based on two factors: the type of animal doing the eating and the type of animal being eaten. Unfortunately, C++ provides no language mechanism to choose a behavior based on the run-time type of more