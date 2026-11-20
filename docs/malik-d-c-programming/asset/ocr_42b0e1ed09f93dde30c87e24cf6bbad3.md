+   c. The **private** members of A are hidden in B. They cannot be directly accessed in B. They can be accessed by the member functions (and **friend** functions) of B through the **public** or **protected** members of A.

+   2. If memberAccessSpecifier is **protected**—that is, the inheritance is **protected**—then:

+   a. The **public** members of A are **protected** members of B. They can be accessed by the member functions (and **friend** functions) of B.

+   b. The **protected** members of A are **protected** members of B. They can be accessed by the member functions (and **friend** functions) of B.

+   c. The **private** members of A are hidden in B. They cannot be directly accessed in B. They can be accessed by the member functions (and **friend** functions) of B through the **public** or **protected** members of A.

+   3. If memberAccessSpecifier is **private**—that is, the inheritance is **private**—then:

+   a. The **public** members of A are **private** members of B. They can be accessed by the member functions (and **friend** functions) of B.

+   b. The **protected** members of A are **private** members of B. They can be accessed by the member functions (and **friend** functions) of B.

+   c. The **private** members of A are hidden in B. They cannot be directly accessed in B. They can be accessed by the member functions (and **friend** functions) of B through the **public** or **protected** members of A.

Chapter 13 describes **friend** functions.

Example 11-5 illustrates how the member functions of a derived class can directly access a **protected** member of the base class.

# EXAMPLE 11-5

# (Accessing protected Members in the Derived Class)

Consider the following definition of the class bClass:

```
class bClass
{
public:
   void setData(double);
   void setData(char, double);
   void print() const;
}
```