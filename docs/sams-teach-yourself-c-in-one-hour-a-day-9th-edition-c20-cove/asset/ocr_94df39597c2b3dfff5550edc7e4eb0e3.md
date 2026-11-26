# # Summary

In this lesson, you learned to tap the power of creating inheritance hierarchies in your C++ code by using polymorphism. You learned how to declare and program virtual functions—how they ensure that the derived class implementation overrides the implementation in the base class even if an instance of the base class is used to invoke the virtual method. You saw that pure virtual functions are a special type of virtual functions which ensure that the base class alone cannot be instantiated, making it a perfect place to define interfaces that derived classes must fulfill. Finally, you saw the diamond problem created by multiple inheritance and how virtual inheritance helps you solve it.

# ## Q&A

+   **Q.** Why use the *virtual* keyword with a base class function when code compiles without it?
+   
+   **A.** Without the *virtual* keyword, you are not able to ensure that someone calling `objBase.Function()` will be redirected to `Derived::Function()`. Besides, compilation of code is not the only measure of its quality.

+   **Q.** Why does a compiler create a virtual function table?
+   
+   **A.** A compiler creates a VFT to store function pointers. Such a table ensures that the right virtual function supported in the hierarchy is invoked.

+   **Q.** Should a base class always have a virtual destructor?
+   
+   **A.** Ideally, yes. Only then can you ensure that when someone does a

```
Base* pBase = new Derived();
delete pBase;
```

the *delete* on a pointer of type `base*` results in the destructor `~Derived()` being invoked. This occurs when the destructor `~Base()` is declared *virtual*.

+   **Q.** What is an abstract base class good for when I can't even instantiate it as a standalone class?
+   
+   **A.** An ABC is not meant to be instantiated as a standalone object; rather, it is always meant to be derived from. It contains pure virtual functions that define the minimal blueprint of functions that deriving classes need to implement, thus taking the role of an interface.

+   **Q.** Given an inheritance hierarchy, do I need to use the keyword *virtual* on all declarations of a virtual function or just in the base class?
+   
+   **A.** It is enough to declare a function as `virtual` once, but that declaration has to be in the base class.

+   **Q.** Can I define member functions and have member attributes in an ABC?
+   
+   **A.** Sure you can. Remember that you still cannot instantiate an ABC as it has at least one pure virtual function that needs to be implemented by a deriving class.