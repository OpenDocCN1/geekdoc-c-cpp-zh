# References to Class Objects

References really come into their own when they are used with classes. As with pointers, there is no difference between the way you define and use references to class objects and the way in which you have already defined and used references to variables of primitive types. To define a reference to the object cigar, for instance, you would write this:

```
CBox& rcigar {cigar}; // Define reference to object cigar
```

To use a reference to calculate the volume of the object cigar, you would just use the reference name where the object name would otherwise appear:

```
cout << rcigar.volume(); // Output volume of cigar thru a reference
```

As you may remember, a reference acts as an alias for the object it refers to, so the usage is exactly the same as using the original object name.

# Implementing a Copy Constructor

References are of major importance in the context of parameters and return values in functions, particularly class member functions. Let's return to the copy constructor as a first toe in the water. For the moment, I'll sidestep the question of when you need to write your own copy constructor and concentrate on the problem of how you write it. I'll use the CBox class to make the discussion more concrete.

The copy constructor is a constructor that creates a new object from an existing object of the same type. It therefore needs to accept an object of the class as an argument. You might consider writing the prototype like this:

```
CBox(CBox& initB);
```

Now, think about what happens when this constructor is called. Suppose you write this definition:

```
CBox myBox {cigar};
```

This generates a call of the copy constructor. This seems to be no problem, until you realize that the argument is passed by value. So, before cigar can be passed to the constructor, the compiler needs to arrange to make a copy of it. Naturally, it calls the copy constructor to make a copy of the argument to the copy constructor. Unfortunately, since it is passed by value, this call also needs a copy of its argument to be made, so the copy constructor is called again, and so on and so on. You end up with an infinite number of calls to the copy constructor.

The solution, as I'm sure you have guessed, is to use a const reference parameter. You can write the prototype of the copy constructor like this:

```
CBox(const CBox& initB);
```

Now, the argument to the copy constructor doesn't need to be copied. The argument is used to initialize the reference parameter so no copying takes place. As you remember from the discussion on references, if a parameter to a function is a reference, no copying of the argument occurs when the function is called. The function accesses the argument in the caller function directly. The const qualifier ensures that the argument can't be modified by the function.