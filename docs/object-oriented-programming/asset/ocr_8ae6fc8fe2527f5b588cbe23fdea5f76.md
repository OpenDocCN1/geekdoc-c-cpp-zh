# ## 2.8 Explaining the Forms of Inheritance

In inheritance, a derived class may itself be a base class from which other classes can be derived. This process allows the reusability of code. There is no specific limit on the number of classes that may be derived from one another. In addition, more than one class can be inherited from a single base class. Therefore, based on the level of a base class and the number of base and derived classes, inheritance is classified into the following forms:

+   - Single inheritance
+   - Multilevel inheritance
+   - Hierarchical inheritance
+   - Multiple inheritance
+   - Hybrid inheritance

Let's discuss these forms one by one in the following sections, starting with single inheritance.

# ### Single Inheritance

A form of inheritance where a derived class is inherited from one base class is called single inheritance. Figure 3 shows an example of simple inheritance:

![](bbox=[0.45, 0.44, 0.6, 0.56])

**Figure 3: Displaying Single Inheritance**

Listing 62 shows an example of single inheritance in the SingleInheritance.cpp file (you can find the SingleInheritance.cpp file on the CD in the code\\chapter 2 folder):

# #### Listing 62: Implementing Single Inheritance

```
#include<iostream.h>
class A
{
protected:
int a;
};
class B:public A
{
int b;
public:
void display()
{
a=10;
b=20;
cout<<"Base class variable calling"<<endl;
cout<<"Value in variable a="<<a<<endl;
}
```