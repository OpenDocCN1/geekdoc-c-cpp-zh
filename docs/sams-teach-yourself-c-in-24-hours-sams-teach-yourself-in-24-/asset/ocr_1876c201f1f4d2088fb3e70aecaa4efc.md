This works, but what happens if you assign dallas to itself:

```
dallas = dallas;
```

No programmer is likely to do this on purpose, but the class must be able to handle this situation because it can happen by accident. References and dereferenced pointers might hide the fact that an object is being assigned to itself.

If you don't guard against this problem, the self-assignment causes dallas to delete its own memory allocation. After it does, when it's ready to copy the memory from the right side of the assignment, that memory is gone.

This can be prevented if the assignment operator checks to see whether the right side of the assignment operator is the object itself using the this pointer.

The Assignment class in Listing 15.5 uses overloading to define a custom assignment operator and avoids the same-object problem.

# LISTING 15.5 The Full Text of Assignment.cpp

```
1: #include <iostream>
2:
3: #include <Tricycle>
4: {
5:   public:
6:     Tricycle();
7:     // copy constructor and destructor use default
8:     // int getSpeed() const { return *speed; }
9:     void setSpeed(int newSpeed) { *speed = newSpeed; }
10:
11:     Tricycle operator=(const Tricycle&);
12:
13:   private:
14:     int *speed;
15:   };
16:
17:   Tricycle::Tricycle()
18:   {
19:     speed = new int;
20:     *speed = 5;
21:   }
22:
23:   Tricycle Tricycle::operator=(const Tricycle& rhs)
24:   {
25:     if (this == &rhs)
26:       return *this;
27:     delete speed;
28:     speed = new int;
29:     *speed = rhs.getSpeed();
30:     return *this;
31:   }
32:
33:   int main()
34:   {
35:     Tricycle wichita;
    std::cout << "Wichita's speed: " << wichita.getSpeed()
```