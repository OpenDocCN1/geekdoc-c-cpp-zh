The statement college::display() is to display the college name and the city of the college. The statement cout << dname; displays the department name.

The class teacher is derived from the class dept. tname and qualification are the member data of the teacher class representing teacher name and the qualification of the teacher. The get() and display() are the input and output functions for the class.

```
```cpp
void get()
{
    dept :: get();
    cout << "Enter tname and qualification\n";
    cin >> tname;
    cin >> qualification;
}
```
```

The statement dept::get() is to accept the cname, city, dname and nof values . The statements cin >> tname; cin >> qualification;

accept the name and qualification.

Note the definition of display() in teacher class which is given as:

```
```cpp
void display()
{
    dept :: display();
    cout << "Teacher = " << tname << "\n";
    cout << "Qualification = " << qualification;
}
```
```

The statement dept :: display() is to display the cname, city, dname. The statements cout << "Teacher = " << tname << "\n"; cout << "Qualification = " << qualification;

display tname and qualification.

In the main(), t is declared to be an object of teacher class. Because of the multilevel inheritance the object t comes packaged with the member data cname, city, dname, nof, tname and qualification. The statement t.get(); thus accepts the values of the member data and the statement t.display(); displays the values of all the member data.

# 16.5 Hierarchical Inheritance

Suppose A, B and C are three classes and the classes B and C are derived from the class A. It is said to exhibit hierarchical inheritance. In hierarchical inheritance, there is only one base class and more than one derived class. In essence hierarchical inheritance is the reverse of multiple inheritance. Symbolically, it is denoted as follows: