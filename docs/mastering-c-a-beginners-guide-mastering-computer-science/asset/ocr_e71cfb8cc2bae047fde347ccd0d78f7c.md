```
{
    return "red";
}
public int GetMileage()
{
    return 24;
}
}
```

Now, to access Car class, we need to create the object of the Car class and then access its Methods and objects:

```
//It is also considered as an "Instance of
a Car Class"
Car objCar = new Car ();
//Accessing Car class methods
objCar.GetColor ();
objCar.GetMileage ();
```

# Method

Methods are a kind of function defined interior the body of a class. They are used to carry out operations with the attributes of your objects. Methods bring modularity to your programs.

Methods are important in the encapsulation concept of the OOP paradigm as it is clearly explained through an example that we might have a Connect() method in your AccessDatabase class. We need not be aware of how precisely the method Connect() attach to the database. We are only aware that it is used to connect to a database. This is crucial in dividing responsibilities in programming, particularly in large applications.