two calls to getname():
1. The call getname() returns Dr. Indiana Jones because the function is called through proof, which has type faculty*. The compiler calls the faculty version getname().
2. The call pd->getname() returns Indiana Jones without the "Dr." because the function is called through the pointer pd->getname(), which is a pointer to person. The compiler calls the Person version getname().

# The Difference Between Overloading and Overriding

Both overloading and overriding involve the definition of different functions with the same name. There are differences between the two concepts, however. Overriding can only be done in the context of inheritance, and refers to the defining of a member function by a derived class that redefines a member function of its base class with the same name and parameter list. Overloading refers to the definition of different functions within the same class with the same name and different parameter lists. Overloading can also refer to the definition of different functions with different parameter lists at the global level.

# Gaining Access to an Overridden Member Function

If a derived class overrides a base class member function, member functions of the derived class that would have otherwise called the overridden base class member function will now call the version in the derived class. It is occasionally useful to be able to call the overridden version. In fact, the new member function of the derived class may want to call the base class member