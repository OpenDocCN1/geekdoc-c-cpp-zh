+   - earlier, introduced **public** and **private** access specifiers for class members
+   - in context of inheritance, another access specifier becomes relevant, namely, **protected**
+   - member declared in protected section of class can only be accessed by
+     - member functions and friends of that class; and
+     - by member functions and friends of *derived classes*
+   - protected members used to provide developers of derived classes access to some inner workings of base class without exposing such inner workings to everyone
+   - usually, bad idea to use protected access for data members (for similar reasons that using public access for data members is usually bad)
+   - protected access usually employed for function members