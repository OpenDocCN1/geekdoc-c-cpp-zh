```
{ width=a; height=b; }
virtual int area () =0;
};
```

Notice how we appended =0 to virtual int area () instead of specifying an implementation for the function.

This type of function is called a pure virtual function, and all classes that contain at least one pure virtual function are abstract base classes.

The main difference between an abstract base class and a regular polymorphic class is that because in abstract base classes at least one of its members lacks implementation we cannot create instances (objects) of it.

But a class that cannot instantiate objects is not totally useless. We can create pointers to it and take advantage of all its polymorphic abilities. Therefore a declaration like:

```
CPolygon poly;
```

would not be valid for the abstract base class we have just declared, because tries to instantiate an object.

Nevertheless, the following pointers:

```
CPolygon *
ppoly1;
CPolygon *
ppoly2;
```

would be perfectly valid.

This is so for as long as CPolygon includes a pure virtual function and therefore it's an abstract base class.

However, pointers to this abstract base class can be used to point to objects of derived classes.

Here you have the complete example: