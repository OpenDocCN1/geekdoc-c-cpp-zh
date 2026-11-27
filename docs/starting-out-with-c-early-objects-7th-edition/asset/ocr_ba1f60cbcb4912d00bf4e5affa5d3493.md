```
Person *pChild = e.addChild("Chris", male);
f.addChild("John");
```

There is also a method

```
void AddParent(Person *p);
```

that is used to record the fact that one person is the parent of another. The class also has an overloaded stream operator that outputs the data in a Person object using an MFC-like `<<` operator. Figure 19-5 shows how the classes that can be used to access information about various members of the class objects. These additional functions can be seen in lines 29-34 of the program listing.

# Program 19-5

```
// This program uses a generalization of binary trees to build
// genealogy trees.
// Author: ...
// ...
#include <iostream>
// ...
using namespace std;
// ...
// Person class represents a person participating in a genealogy.
class Person : public CObject {
    // ...
    string name;
    string gender;
    vector<Person *> parents;
    vector<Person *> children;
    void addParent(Person *p);
public:
    Person(string name = "Noname", Gender g);
    // ...
    void addChild(Person *p);
    // ...
    Person *getParent(int k);
    // ...
    friend ostream operator << (ostream &out, Person p);
    // ...
    // Member functions for getting various Person info
    string getName() { return name; }
    // ...
    int getNumParents() { return parents.size(); }
    // ...
    int getNumChildren() { return children.size(); }
    // ...
    Person *getParent(int k);
    Person *getChild(int k);
```