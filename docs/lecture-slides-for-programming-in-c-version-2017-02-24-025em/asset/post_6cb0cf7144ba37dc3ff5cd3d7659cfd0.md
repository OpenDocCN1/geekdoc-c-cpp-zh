
```cpp
#include <iostream>

int main()
{
    int count = 5;
    // Must use mutable in order to be able to
    // modify count member.
    auto get_count = [count]() mutable -> int {
        return count++;
    };

    int c;
    while ((c = get_count()) < 10) {
        std::cout << c << '\n';
    }
}
```

- operator() is declared as const member function unless mutable keyword used
- const member function cannot change (non-static) data members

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
    func = [](int x){return x % modulus;};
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

- above code has very serious bug; what is it?

### Dangling References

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

- in SPLEL software, triangle scan conversion performed by scan_triangle template function
- declaration:

```cpp
template <class T, class F>
void scan_triangle(T a_x, T a_y, T b_x, T b_y,
                   T c_x, T c_y, unsigned mask, F scan_line);
```

- scan_line is functor to handle single horizontal scan within triangle
- scan_line has signature:

```cpp
void scan_line(T y, T x_min, T x_max,
               unsigned left_mask, unsigned right_mask,
               unsigned mid_mask);
```

## Section 2.6.1

### References

Herb Sutter. Lambdas, Lambdas Everywhere, Professional Developers Conference (PDC), Redmond, WA, USA, October 27–29, 2010.

Herb Sutter. C++0x Lambda Functions, Northwest C++ Users' Group (NWCPP), Redmond, WA, USA, May 18, 2011. https://vimeo.com/23975522.

## Section 2.7

### Classes and Inheritance

## Section 2.7.1

### Derived Classes and Class Hierarchies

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

### Derived Classes (Continued)

- can more clearly express intent by explicitly identifying relationship between classes
- can facilitate code reuse by leverage existing code
- interface inheritance: allow different derived classes to be used interchangeably through interface provided by common base class
- implementation inheritance: save implementation effort by sharing capabilities provided by base class

```cpp
1 #include <string>
2
3 class Person {
4 public:
5     Person(const std::string& family_name,
6            const std::string& given_name) :
7        family_name_(family_name), given_name_(given_name) {}
8     std::string family_name() const {return family_name_;}
9     std::string given_name() const {return given_name_;}
10    std::string full_name() const
11    {return family_name_ + ", " + given_name_;}
12    // ...
13 private:
14    std::string family_name_;
15    std::string given_name_;
16 };
```

```cpp
#include <string>

class Student {
public:
    Student(const std::string& family_name,
        const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {
        // NEW
    }
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return family_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}
    std::string student_id() {return student_id_;} // NEW
private:
    std::string family_name_;
    std::string given_name_;
    std::string student_id_; // NEW
};
```

```cpp
// include definition of Person class here

class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id(student_id) {}
    std::string student_id() {return student_id;}
private:
    std::string student_id;
};
```

### Complete Inheritance Example

```cpp
1 #include <string>
2
3 class Person {
4 public:
5     Person(const std::string& family_name,
6            const std::string& given_name) :
7        family_name_(family_name), given_name_(given_name) {}
8     std::string family_name() const {return family_name_;}
9     std::string given_name() const {return given_name_;}
10    std::string full_name() const
11    {return family_name_ + ", " + given_name_;}
12
13    // ... (including virtual destructor)
14 private:
15    std::string family_name_;
16    std::string given_name_;
17 };
18
19 class Student : public Person {
20 public:
21    Student(const std::string& family_name,
22            const std::string& given_name,
23            const std::string& student_id) :
24    Person(family_name, given_name),
25    student_id_(student_id) {}
26    std::string student_id() {return student_id;}
27 private:
28    std::string student_id_;
29 };
```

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

![](img/c86dde5803a22b036ed54d757bc4f205_368_0.png)

- class definitions:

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

- inheritance diagram:

![](img/c86dde5803a22b036ed54d757bc4f205_369_0.png)

each of Employee, Student, and Alumnus is a Person; each of Faculty and Staff is an Employee; each of Undergrad and Grad is a Student.
