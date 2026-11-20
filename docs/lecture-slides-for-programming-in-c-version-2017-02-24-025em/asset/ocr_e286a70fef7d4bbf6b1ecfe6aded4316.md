+   - when looking at code for derived class, often not possible to determine if member function intended to override virtual function in base class (or one of its base classes)
+   - can sometimes lead to bugs where programmer expects member function to override virtual function when function not virtual
+   - override qualifier used to indicate that member function is expected to override virtual function in parent class; must come at end of function declaration
+   - example:
+     ```cpp
+     class Person {
+     public:
+         virtual void print() const;
+         // ...
+     };
+   
+     class Employee : public Person {
+     public:
+         void print() const override; // must be virtual
+         // ...
+     };
+     ```