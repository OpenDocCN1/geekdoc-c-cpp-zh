# Program 11-19 (continued)

```
9 const string dName[] =
10    {"Archeology", "Biology", "Computer Science"};
11
12 const string cName[] =
13    {"Freshman", "Sophomore", "Junior", "Senior"};
14
15 int main()
16 {
17    // Create Faculty and Student objects
18    Faculty prof("Indiana Jones", ARCHEOLOGY);
19    Student st("Sean Bolster", ARCHEOLOGY, &prof);
20    cout << "Professor " << prof.getName() << " teaches "
21       << dName[prof.getDepartment()] << "." << endl;
22
23    // Get student's advisor
24    Person *pAdvisor = st.getAdvisor();
25    cout << st.getName() << "'s advisor is "
26       << pAdvisor->getName() << "." << endl;
27
28    return 0;
29 }
```

```
Program Output
Professor Indiana Jones teaches Archeology.
Sean Bolster's advisor is Indiana Jones.
```

Although our example does not show it, member functions of a base class can be declared protected as well. Protected member functions can be called by member functions of derived classes, and by friend functions and friend classes.

# Base Access Specifications

In addition to public, C++ permits the use of protected and private as base access specifications, as illustrated in the following (incompletely specified) examples

```
class Cat : protected Feline
{
};
```

```
class Dog : private Canine
{
};
```

Be careful not to confuse base access specification with member access specification. Member access specification determines the type of access for members defined in the class, whereas base access specification determines the type of access for inherited members. Table 11-2 and Figure 11-8 show the interplay between member access specification in the base class and base class specification that determines access to the inherited member.