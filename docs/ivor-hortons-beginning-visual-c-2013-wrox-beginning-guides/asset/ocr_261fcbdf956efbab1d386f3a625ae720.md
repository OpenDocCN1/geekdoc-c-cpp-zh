# WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Classes | A class provides a means of defining your own data types. They can reflect whatever types of objects your particular problem requires. |
| Class members | A class can contain data members and function members. The function members of a class always have free access to the data members of the same class. |
| Class constructors | Objects of a class are created and initialized using member functions called constructors. A constructor is called automatically when you define an object. Constructors may be overloaded to provide different ways of initializing an object. |
| The default constructor | The compiler will supply a default constructor in a class that has no constructors defined. The default constructor has no parameters and does nothing. Defining any constructor in a class inhibits the insertion of the default constructor so if you need it, you must specify it. |
| Explicit constructors | Constructors specified using the explicit keyword can only be called explicitly, and therefore cannot be used for implicit conversions from another type. This is only relevant for one-arg constructors and constructors with multiple default arguments. |
| Member initializer list | Class members can be initialized in a member initializer list in the class header. Initializing members in this way is more efficient than using assignments in the body of the constructor. |
| Delegating constructors | A constructor can call another constructor in the same class, but only in its constructor initializer list. The constructor call must be the only thing in the initializer list. |
| Class member access | Members of a class can be specified as public, in which case, they are freely accessible by any function in a program. Members may be specified as private, in which case, they may only be accessed by member functions or friend functions of the class. |
| Static class members | Members of a class can be defined as static. Only one instance of each static data member of a class exists, which is shared amongst all instances of the class, no matter how many objects of the class are created. Static function members have no this pointer. |
| The pointer this | Every non-static function of a class contains the pointer this, which points to the object for which the function was called. |