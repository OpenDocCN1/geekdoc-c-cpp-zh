# 10.6 RULES FOR VIRTUAL FUNCTION

There are some rules for using virtual functions. You must keep these rules in your mind when you are dealing with virtual functions failing which compiler may flash errors. The rules are :

+   1. They cannot be declared outside the class *i.e.*, must be member of some class.
+   2. They can be called using object pointers and even using objects but actual works can be seen only with pointers.
+   3. They cannot be declared as static.
+   4. Virtual constructor is not possible but we can have virtual destructor.
+   5. A virtual function can be friend to another class.
+   6. Making a virtual function in base class is simply a choice for the derived class. The derived class may or may not override virtual function of the base class.
+   7. In the absence of virtual keyword, the function to be invoked is determined by the type of pointer. The compiler does not check what type of object is stored in the pointer.
+   8. When virtual keyword is present, functions are called on the basis of which type of object pointer hold in it.
+   9. Never use ++ or -- operator on pointer of base class pointer to get the next object of derived class. It will only forward/backward the pointer relative to its own class type.
+   10. Pointers follow the hierarchy of inheritance and pay regards to the older. That is, we can store in a pointer of base class address of any derived class object, but in a pointer of derived class we cannot store object of first class.

# 10.7 PURE VIRTUAL FUNCTION AND ABSTRACT CLASS

A pure virtual function is a function which has its body set to 0 *i.e.*, the pure virtual function does not have any body. A function declared in a way as shown :

```
virtual void set ( ) =0;
```

It is known as pure virtual function. Here = 0 does not mean that function show is equal to 0. It simply means that the virtual function show has no body. The pure virtual function act as an interface and any class which inherits the class in which pure virtual function is present, has to provide the implementation for the function show.

Any class which contains at least a pure virtual function is termed as an abstract class. An abstract class is a class whose objects cannot be created. As its objects cannot be created, this class has to be inherited by some other class. The derived class must define the implementation of all the pure virtual function presents in the class. If the derived class does not define all the pure virtual function than derived class also becomes abstract class. It is not necessary that all functions in an abstract class must be pure virtual. An abstract class may have other virtual or non-virtual functions, data members which may be used by the objects of derived classes. As said earlier objects of an abstract class cannot be created but pointers and references of an abstract class can be created.

The concept behind abstract class is to force derived classes to redefine pure virtual functions as per their requirements and features they posses.