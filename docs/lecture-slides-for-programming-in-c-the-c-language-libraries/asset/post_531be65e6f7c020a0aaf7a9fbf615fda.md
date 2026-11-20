
## Types of Inheritance

- three types of inheritance with respect to access protection: public, protected, and private
- these three types of inheritance differ in terms of accessibility, in derived class, of members inherited from base class
- private parts of base class are always inaccessible in derived class, regardless of whether public, protected, or private inheritance used
- if this were not the case, all access protection could simply be bypassed by using inheritance
- access specifiers for members accessible in derived class chosen as follows:

| Access Specifier in Base Class | Public Inheritance | Protected Inheritance | Private Inheritance |
| :--- | :--- | :--- | :--- |
| public | public | protected | private |

## Types of Inheritance (Continued)

- for struct, defaults to public inheritance
- for class, defaults to private inheritance
- public and protected/private inheritance have different use cases, as we will see later

## Inheritance and Member Access Example

```
class Base {
public:
void f();
protected:
void g();
private:
int x;
};

class Derived_1 : public Base {
// f is public
// g is protected
// x is not accessible from Derived_1
};

class Derived_2 : protected Base {
// f is protected
// g is protected
// x is not accessible from Derived_2
};

class Derived_3 : private Base {
// f is private
// g is private
// x is not accessible from Derived_3
};
```

## Public Inheritance Example

```
1 class Base {
2 public:
3   void func_1();
4 protected:
5   void func_2();
6 private:
7   int x_;
8 };
9
10 class Derived : public Base {
11 public:
12   void func_3() {
13     func_1(); // OK
14     func_2(); // OK
15     x_ = 0; // ERROR: inaccessible
16   }
17 };
18
19 struct Widget : public Derived {
20   void func_4() { func_2(); } // OK
21 };
22
23 int main() {
24   Derived d;
25   d.func_1(); // OK
26   d.func_2(); // ERROR: inaccessible
27   d.x_ = 0; // ERROR: inaccessible
28 }
```

## Protected Inheritance Example

```
class Base {
public:
    void func_1();
protected:
    void func_2();
private:
    int x_;
};

class Derived : protected Base {
public:
    void func_3() {
        func_1(); // OK
        func_2(); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4() { func_2(); } // OK
};

int main() {
    Derived d; // OK: defaulted constructor is public
    d.func_1(); // ERROR: inaccessible
    d.func_2(); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

```cpp
1 class Base {
2 public:
3     void func_1();
4 protected:
5     void func_2();
6 private:
7     int x_;
8 };
9
10 class Derived : private Base {
11 public:
12     void func_3() {
13         func_1(); // OK
14         func_2(); // OK
15         x_ = 0; // ERROR: inaccessible
16     }
17 };
18
19 struct Widget : public Derived {
20     void func_4() { func_2(); } // ERROR: inaccessible
21 };
22
23 int main() {
24     Derived d; // OK: defaulted constructor is public
25     d.func_1(); // ERROR: inaccessible
26     d.func_2(); // ERROR: inaccessible
27     d.x_ = 0; // ERROR: inaccessible
28 }
}
```

## Public Inheritance

- public inheritance is inheritance in traditional object-oriented programming sense

- public inheritance models an *is-a* relationship (i.e., derived class object is a base class object)

- most common form of inheritance

- inheritance relationship visible to all code

```
#include <string>

class Person {
public:
    Person(const std::string& family_name, const std::string&
           given_name) : family_name_(family_name),
           given_name_(given_name) {}
    std::string family_name() const
    {return family_name_;}
    std::string given_name() const
    {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}

private:
    std::string family_name_;
    std::string given_name_;
};

class Student : public Person {
public:
    Student(const std::string& family_name, const std::string&
            given_name, const std::string& student_id) :
            Person(family_name, given_name), student_id_(student_id) {}
    std::string student_id() const
    {return student_id_;}

private:
    std::string student_id_;
};
```

- protected and private inheritance not inheritance in traditional object-oriented programming sense (i.e., no is-a relationship)
- form of implementation inheritance
- *implemented-in-terms-of* relationship (i.e., derived class object implemented in terms of a base class object)
- in case of protected inheritance, inheritance relationship only seen by derived classes and their friends and class itself and its friends
- in case of private inheritance, inheritance relationship only seen by class itself and its friends (not derived classes and their friends)
- except in special circumstances, normally bad idea to use inheritance for composition
- one good use case for private/protected inheritance is in policy-based design, which exploits empty base optimization (EBO)

## Policy-Based Design Example: Inefficient Memory Usage

```
#include <mutex>

class ThreadSafePolicy {
public:
    void lock() {mutex_.lock();}
    void unlock() {mutex_.unlock();}
private:
    std::mutex mutex_;
};

class ThreadUnsafePolicy {
public:
    void lock() {} // no-op
    void unlock() {} // no-op
};

template<class ThreadSafetyPolicy>
class Widget {
    ThreadSafetyPolicy policy_;
    // ...
};

int main() {
    Widget<ThreadUnsafePolicy> w;
    // w.policy_ has no data members, but
    // sizeof(w.policy_) >= 1
    // inefficient use of memory
}
```

## Policy-Based Design Example: Private Inheritance and EBO

```
#include <mutex>

class ThreadSafePolicy {
public:
    void lock() {mutex_.lock();}
    void unlock() {mutex_.unlock();}
private:
    std::mutex mutex_;
};

class ThreadUnsafePolicy {
public:
    void lock() {} // no-op
    void unlock() {} // no-op
};

template<class ThreadSafetyPolicy>
class Widget : ThreadSafetyPolicy {
// ...
};

int main() {
    Widget<ThreadUnsafePolicy> w;
    // empty-base optimization (EBO) can be applied
    // no memory overhead for no-op thread-safety policy
}
```

## Inheritance and Constructors

- by default, constructors not inherited
- often, derived class introduces new data members not in base class
- since base-class constructors cannot initialize derived-class data members, inheriting constructors from base class by default would be bad idea (e.g., could lead to uninitialized data members)
- in some cases, however, base-class constructors may be sufficient to initialize derived-class objects
- in such cases, can inherit all non-special base-class constructors with using statement
- special constructors (i.e., default, copy, and move constructors) cannot be inherited
- constructors to be inherited with using statement may still be hidden by constructors in derived class

```cpp
class Base {
public:
    Base() : i_(0.0), j_(0) {}
    Base(int i) : i_(i), j_(0) {}
    Base(int i, int j) : i_(i), j_(j) {}
    // ... (other non-constructor members)
private:
    int i_, j_;
};

class Derived : public Base {
public:
    // inherit non-special constructors from Base
    // (default constructor not inherited)
    using Base::Base;
    // default constructor is implicitly declared and
    // not inherited
};

int main() {
    Derived a;
    // invokes non-inherited Derived::Derived()
    Derived b(42, 42);
    // invokes inherited Base::Base(int, int)
}
```

## Inheriting Constructors Example

```
class Base {
public:
    Base() : i_(0), j_(0), k_(0) {}
    Base(int i, int j) : i_(i), j_(j), k_(0) {}
    Base(int i, int j, int k) : i_(i), j_(j), k_(k) {}
    // ... (other non-constructor members)
private:
    int i_, j_, k_;
};

class Derived : public Base {
public:
    // inherit non-special constructors from Base
    // (default constructor not inherited)
    using Base::Base;
    // following constructor hides inherited constructor
    Derived(int i, int j, int k) : Base(-i, -j, -k) {}
    // no implicitly-generated default constructor
};

int main() {
    Derived b(1, 2);
    // invokes inherited Base::Base(int, int)
    Derived c(1, 2, 3);
    // invokes Derived::Derived(int, int, int)
    // following would produce compile-time error:
    // Derived a; // ERROR: no default constructor
}
```
