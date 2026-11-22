In Listing 70, the College, External, and Correspondence classes are inherited from the DelhiUniversity class, and the MorningCollege and EveningCollege classes are inherited from the College class. Note that the MumbaiUniversity class is not a base class or a derived class of any of these classes, but a stand alone class. The Student class is derived from the MumbaiUniversity, MorningCollege, EveningCollege, External, and Correspondence classes (in the same order). Each class has a pair of constructor and destructor of its own. The derived class, Student, has two member functions, acceptData() and displayData(). In addition, in the main() function, the s object of the Student class invokes the constructor, destructor, and functions of all the classes according to the order of inheritance of these classes. Let's learn how to create and use pointer to objects in the next subsection.

# ## 2.9 Creating and Using Pointer to Objects

In C++, you can implement polymorphism through function overloading, operator overloading and dynamic binding by using virtual functions. Dynamic binding is the practical implementation of the concept of dynamic polymorphism. Before explaining dynamic binding, let's explain polymorphism and dynamic polymorphism. The phenomenon in which something appears in more than one form is called polymorphism. Polymorphism can be subdivided into two forms: static polymorphism and dynamic polymorphism. This section concentrates on dynamic polymorphism, which is applied in C++ when a derived class overrides a function declared in a base class.

Dynamic polymorphism refers to an entity changing its form, depending on the role or context in which the entity will be used. This concept may be treated as analogous to a chameleon changing its color under different circumstances. A function is said to exhibit dynamic polymorphism when it exists in more than one form at runtime. The matching of a function call, by the C++ compiler, with the correct function definition at run time is called dynamic binding. However, to implement dynamic binding, the concept of virtual functions is important. You will learn about the virtual functions in the next section of this chapter.

In C++ programming, you can also create pointer type objects of a class. A pointer is a variable that stores the memory address of another variable. You can also obtain a value a pointer refers to. This process of obtaining a value a pointer refers to is called dereferencing the pointer. You can create a pointer to class objects in the same way as you create structure variables. The syntax to create a pointer object of a class is as follows:

```
class Employee
{
public:
int x;
void employeeDetails()
{
...
}
};
void main()
{
Employee emp;					/*Creating a class object*/
Employee *ptremp;				/*Creating a pointer object of a class
type*/
ptremp=&emp;				/*Initializing pointer object with the
normal object of the class*/
```