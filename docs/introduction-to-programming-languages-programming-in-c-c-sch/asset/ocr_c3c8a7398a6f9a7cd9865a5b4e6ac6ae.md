```
pl->display(); // the function defined in current class is invoked
invoked
}
```

Since the Personnel class also has the function display(), the compiler will not complain. However, since display() is redefined in the derived classes, polymorphism will cause the redefined display() function to be called, thus allowing the information specific to the node to be printed. For example, the display() function in the Student class could be defined as follows, in which the class-specific members GPA and major can be printed.

```
Student::display() {
    cout << "name = " << name << endl;
    cout << "id = " << id << endl;
    cout << "birthday = " << birthday << endl;
    cout << "Contact->address = " << Contact->address << endl;
    cout << "Contact->phone = " << Contact->phone << endl;
    cout << "Contact->email = " << Contact->email << endl;
    cout << "GPA = " << GPA << endl;
}
```

# 3.4.5 Polymorphism and type checking

As we have seen in the previous subsection, although polymorphism allows us to move a pointer from a base class object to a derived class object, it only allows us to access members inherited from the base class. It does not allow us to access the new members defined in the derived class. Observe a further example:

```
Personnel *p = new Personnel(); // link a Personnel object to p.
Employee *e = new Employee(); // link an Employee object to e.
Faculty *f = new Faculty(); // link a Faculty object to f.
```

then, according to polymorphism, we can use the pointer p to access the objects of the derived class:

```
p = e; // p is now pointing to the object pointed by e.
p->id = 123; // Now we use p to access members in Employee object.
p = f; // p is now pointing to the object pointed by f.
p->id = 124; // Now we use p to access members in Faculty object.
```

However, we cannot access the members that do not exist in the base class. For example, if we write the following statements in our program:

```
p = e;
strcpy(p->department, "computer science");
```

we will have a compilation error. The reason is: classes in C++ are essentially user-defined types. Static type checking is enforced by the compiler. After we have moved the Personnel class pointer to an Employee class's object and then access p->id, the compiler will consider that we are still accessing the Personnel class's member, and thus it will not complain. However, if we try to access p->department, the compiler will not be able to find the member department in the Personnel class and thus the compiler will report a compilation error.