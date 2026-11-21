```
class Horse : Mammal
{
    ...
}

class Whale : Mammal
{
    ...
}
...
Horse myHorse = new Horse(...);
Whale myWhale = myHorse; // error - different types
```

However, it's possible to refer to an object from a variable of a different type as long as the type used is a class that is higher up the inheritance hierarchy. So, the following statements are legal:

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse; // legal, Mammal is the base class of Horse
```

If you think about it in logical terms, all horses are mammals, so you can safely assign an object of type Horse to a variable of type Mammal. The inheritance hierarchy means that you can think of a Horse object simply as a special type of Mammal object; it has everything that a Mammal object has with a few extra bits defined by any methods and fields you added to the Horse class. You can also make a Mammal variable refer to a Whale object.

There is one significant limitation, however: when referring to a Horse or Whale object by using a Mammal variable, you can access only methods and fields that are defined by the Mammal class. Any additional methods defined by the Horse or Whale class are not visible through the Mammal class.

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse;
myMammal.Breathe(); // OK - Breathe is part of the Mammal class
myMammal.Trot(); // error - Trot is not part of the Mammal class
```

> Note The preceding discussion explains why you can assign almost anything to an object variable. Remember that object is an alias for System.Object, and all classes inherit from System.Object, either directly or indirectly.

Be warned that the converse situation is not true. You cannot unreservedly assign a Mammal object to a Horse variable:

```
Mammal myMammal = new Mammal(...);
Horse myHorse = myMammal; // error
```

This looks like a strange restriction, but remember that not all Mammal objects are Horse objects. Some might be Whale objects. You can assign a Mammal object to a Horse object as long as you first check that the Mammal object is really a Horse object, by using the as or is operator or by using a cast. (Chapter 7, "Creating and managing classes and objects," discusses the is and as operators and casts.)

The code example that follows uses the as operator to check that myMammal refers to a Horse object, and if it does, the assignment to myHorseAgain results in myHorseAgain referring to the same