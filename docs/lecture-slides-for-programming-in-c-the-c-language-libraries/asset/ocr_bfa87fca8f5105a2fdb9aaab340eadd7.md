```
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