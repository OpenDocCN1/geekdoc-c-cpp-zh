# Complete Inheritance Example

```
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
23            const std::string& student_id),
24    Person(family_name, given_name),
25    student_id_(student_id) {}
26    std::string student_id() {return student_id;}
27 private:
28    std::string student_id_;
29 };
```