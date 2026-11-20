
## constexpr Lambdas

```cpp
#include <iostream>
#include <array>

template <typename T>
constexpr auto multiply_by(T i) {
    return [i](auto j) {return i * j;};
    // OK: lambda is literal type so members
    // are automatically constexpr
}

int main() {
    constexpr auto mult_by_2 = multiply_by(2);
    std::array<int, mult_by_2(8)> a;
    std::cout << a.size() << '\n';
}
```

## Comparison Functors for Containers

```cpp
#include <iostream>
#include <vector>
#include <set>

int main() {
   // The following two lines are the only important ones:
   auto cmp = [](int* x, int* y){return *x < *y;};
   std::set<int*, decltype(cmp)> s(cmp);

   // Just for something to do:
   // Print the elements of v in sorted order with
   // duplicates removed.
   std::vector<int> v = {4, 1, 3, 2, 1, 1, 1};
   for (auto& x : v) {
      s.insert(&x);
   }
   for (auto x : s) {
      std::cout << *x << '\n';
   }
}
```

- note that s is not default constructed
- since closure types not default constructible, following would fail:
  std::set<int*, decltype(cmp)> s;
- note use of decltype in order to specify type of functor

```cpp
#include <iostream>
#include <vector>
#include <functional>

std::vector<int> vec{2000, 4000, 6000, 8000, 10000};
std::function<int(int)> func;

void do_stuff()
{
    int modulus = 10000;
    func = [&](int x){return x % modulus;};
    for (auto x : vec) {
        std::cout << func(x) << '\n';
    }
}

int main()
{
    do_stuff();
    for (auto x : vec) {
        std::cout << func(x) << '\n';
    }
}
```

above code has very serious bug; what is it?

- if some objects captured by reference, closure can hold dangling references
- responsibility of programmer to avoid such problems
- if will not cause performance issues, may be advisable to capture by value (to avoid problem of dangling references)
- dangling-reference example:

```cpp
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [&](double x){return a * x + b;};
}
int main() {
    auto f = linear(2.0, -1.0);
    // bad things will happen here
    std::cout << f(1.0) << '\n';
}
```

## Section 2.6.1

### References

- 1. Herb Sutter. Lambdas, Lambdas Everywhere, Professional Developers Conference (PDC), Redmond, WA, USA, Oct. 27–29, 2010. Available online at https://youtu.be/rcgRY7s0A58.
- 2. Herb Sutter. C++0x Lambda Functions, Northwest C++ Users' Group (NWCPP), Redmond, WA, USA, May 18, 2011. Available online at https://vimeo.com/23975522.

## Section 2.7

### Classes and Inheritance

## Section 2.7.1

### Derived Classes and Class Hierarchies

### Derived Classes

- sometimes, want to express commonality between classes
- want to create new class from existing class by adding new members or replacing (i.e., hiding/overriding) existing members
- can be achieved through language feature known as inheritance
- generate new class with all members of already existing class, excluding special member functions (i.e., constructors, assignment operators, and destructor)
- new class called derived class and original class called base class
- derived class said to inherit from base class
- can add new members (not in base class) to derived class
- can hide or override member functions from base class with new version
- syntax for specifying derived class:
  `class derived_class : base_class_specifiers`
- derived_class is name of derived class; base_class_specifiers provide base-class information

- can more clearly express intent by explicitly identifying relationship between classes
- can facilitate code reuse by leverage existing code
- interface inheritance: allow different derived classes to be used interchangeably through interface provided by common base class
- implementation inheritance: save implementation effort by sharing capabilities provided by base class

```cpp
#include <string>

class Person {
public:
    Person(const std::string& family_name,
           const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {}
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}

    // ...

private:
    std::string family_name_;
    std::string given_name_;
};
```

```cpp
1 #include <string>
2
3 class Student {
4 public:
5     Student(const std::string& family_name,
6             const std::string& given_name) :
7             family_name_(family_name), given_name_(given_name) {}
8     // NEW
9     std::string family_name() const {return family_name_;}
10    std::string given_name() const {return given_name_;}
11    std::string full_name() const
12    {return family_name_ + ", " + given_name_;}
13    std::string student_id() {return student_id_;} // NEW
14 private:
15    std::string family_name_;
16    std::string given_name_;
17    std::string student_id_; // NEW
18 };
```

```cpp
// include definition of Person class here

class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id_(student_id) {}
    std::string student_id() {return student_id_;}
private:
    std::string student_id_;
};
```

### Complete Inheritance Example

```cpp
#include <string>
class Person {
public:
    Person(const std::string& family_name,
           const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {}
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}
    // ... (including virtual destructor)
private:
    std::string family_name_;
    std::string given_name_;
};
class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id_(student_id) {}
    std::string student_id() {return student_id_;}
private:
    std::string student_id_;
};
```

### Class Hierarchies

- inheritance relationships between classes form what is called class hierarchy
- often class hierarchy represented by directed (acyclic) graph, where nodes correspond to classes and edges correspond to inheritance relationships
- class definitions:
```cpp
class A { /* ... */ };
class B : public A { /* ... */ };
class C : public A { /* ... */ };
class D : public B { /* ... */ };
class E : public B { /* ... */ };
```
- inheritance diagram:
![](img/da2ec4e77cea642206efbf3f8d9a5caf_426_0.png)

### class definitions:

```cpp
class Person { /* ... */ };
class Employee : public Person { /* ... */ };
class Student : public Person { /* ... */ };
class Alumnus : public Person { /* ... */ };
class Faculty : public Employee { /* ... */ };
class Staff : public Employee { /* ... */ };
class Grad : public Student { /* ... */ };
class Undergrad : public Student { /* ... */ };
```

### inheritance diagram:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_427_0.png)

each of Employee, Student, and Alumnus is a Person; each of Faculty and Staff is an Employee; each of Undergrad and Grad is a Student

- earlier, introduced **public** and **private** access specifiers for class members
- in context of inheritance, another access specifier becomes relevant, namely, **protected**
- member declared in protected section of class can only be accessed by
  - member functions and friends of that class; and
  - by member functions and friends of *derived classes*
- protected members used to provide developers of derived classes access to some inner workings of base class without exposing such inner workings to everyone
- usually, bad idea to use protected access for data members (for similar reasons that using public access for data members is usually bad)
- protected access usually employed for function members
