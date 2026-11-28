# Program 11-4 (continued)

```
Here are the division budget requests:
Division: 1                    $ 100000.00
Auxiliary Office of Division 1 $  50000.00
Division: 2                    $ 200000.00
Auxiliary Office of Division 2 $  40000.00
Division: 3                    $ 300000.00
Auxiliary Office of Division 3 $  70000.00
Division: 4                    $ 400000.00
Auxiliary Office of Division 4 $  65000.00
Total Requests (including main office): $ 1325000.00
```

> **NOTE:** As mentioned before, it is possible to make an entire class a friend of another class. The `Budget` class could make the `Aux` class its friend with the following declaration:
> 
> `friend class Aux;`
> 
> This may not be a good idea, however. Every member function of `Aux` (including ones that may be added later) would have access to the private members of `Budget`. The best practice is to declare as friends only those functions that must have access to the private members of the class.

# Checkpoint

+   11.1 What is the difference between an instance member variable and a static member variable?
+   11.2 Static member variables are declared inside the class declaration. Where are static member variables defined?
+   11.3 Does a static member variable come into existence in memory before, at the same time as, or after any instances of its class?
+   11.4 What limitation does a static member function have?
+   11.5 What action is possible with a static member function that isn't possible with an instance member function?
+   11.6 If class x declares function f as a friend, does function f become a member of class x?
+   11.7 Suppose that class y is a friend of class x, meaning that the member functions of class y have access to all the members of class x. Should the friend key word appear in class y's declaration or in class x's declaration?