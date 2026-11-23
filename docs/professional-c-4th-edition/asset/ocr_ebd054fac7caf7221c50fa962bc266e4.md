make_unique() has been available since C++14. If your compiler is not yet C++14 compliant, you can make your unique_ptr as follows (note that you now have to specify the type, Employee, twice):

```
unique_ptr<Employee> anEmployee(new Employee);
```

You can use the anEmployee smart pointer in the same way as a normal pointer, for example:

```
if (anEmployee) { cout << "Salary: " << anEmployee->salary << endl; }
```

A unique_ptr can also be used to store a C-style array. The following example creates an array of ten Employee instances, stores it in a unique_ptr, and shows how to access an element from the array:

```
auto employees = make_unique<Employee[]>(10); cout << "Salary: " << employees[0].salary << endl;
```

shared_ptr allows for distributed ownership of the data. Each time a shared_ptr is assigned, a reference count is incremented indicating there is one more owner of the data. When a shared_ptr goes out of scope, the reference count is decremented. When the reference count goes to zero, it means there is no longer any owner of the data, and the object referenced by the pointer is freed.

To create a shared_ptr, you should use std::make_shared<>() , which is similar to make_unique<>() :

```
auto anEmployee = make_shared<Employee>(); if (anEmployee) { cout << "Salary: " << anEmployee->salary << endl; }
```

Starting with C++17, you can also store an array in a shared_ptr, whereas older versions of C++ did not allow this. Note however that make_shared<>() of C++17 cannot be used in this case. Here is an example:

```
shared_ptr<Employee[]> employees(new Employee[10]); cout << "Salary: " << employees[0].salary << endl;
```

Chapter 7 discusses memory management and smart pointers in more details, but because the basic use of unique_ptr and shared_ptr is straightforward, they are already used in examples throughout this book.

> NOTE: Raw pointers are only allowed if there is no ownership involved. Otherwise, use unique_ptr by default, and shared_ptr if you need shared ownership. If you know about auto_ptr, forget it; it was deprecated in C++11/14, and has been removed from C++17.