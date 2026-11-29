```
cout<<"Weight #2 = ";
w2.putdata();
cout<<"Total Weight = ";
w3.putdata();
w3.sum_weight(w1,w2);
return 0;
}
```

In this example, the function sum_weight () as well as the argument w2 passed to it by reference are declared as const. Hence, if an attempt is made to alter any data of either w1 (the calling object) or w2 (object passed by reference), a compile-time error is generated.

# const Objects

Like member functions and member function arguments, the objects of a class can also be declared as const. An object declared as const cannot be modified and hence, can invoke only const member functions as these functions ensure not to modify the object. A const object can be created by prefixing the const keyword to the object declaration. Any attempt to change the data members of const objects results in a compile-time error.

The syntax for declaring a const object is

```
const class_name object_name;
```

Whenever an object is declared as const, it needs to be initialized at the time of declaration. However, the object initialization while declaring is possible only with the help of constructors.