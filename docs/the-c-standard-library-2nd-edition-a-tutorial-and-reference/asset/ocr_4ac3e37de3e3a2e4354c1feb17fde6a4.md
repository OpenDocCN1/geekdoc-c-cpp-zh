Tick
Trick
Track
Person: Tick
Person: Trick
Person: Track

This is: nico

Note that you can also pass pointers to objects and even smart pointers to bind():

```
std::vector<Person*> cp;
...
std::for_each (cp.begin(), cp.end(),
               std::bind(&Person::print,
                         std::placeholders::_1));
```

```
std::vector<std::shared_ptr<Person>> sp;
...
std::for_each (sp.begin(), sp.end(),
               std::bind(&Person::print,
                         std::placeholders::_1));
```

Note you can also call modifying member functions:

```
class Person {
public:
  ...
  void setName (const std::string& n) {
    name = n;
  }
};
```

```
std::vector<Person> coll;
...
std::for_each (coll.begin(), coll.end(),
               std::bind(&Person::setName,
                         std::placeholders::_1,
                         "Paul"));      // give all Persons same name
```

Calling virtual member functions also works. If a method of the base class is bound and the object is of a derived class, the correct virtual function of the derived class gets called.