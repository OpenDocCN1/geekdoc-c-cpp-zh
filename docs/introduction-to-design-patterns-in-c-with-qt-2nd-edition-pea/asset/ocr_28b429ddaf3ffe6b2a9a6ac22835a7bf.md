```
class GraduateTeachingFellow :
public Student, public Teacher
{
public:
GraduateTeachingFellow(const Person& p,
const Students& s, const Teacher& t) :
Person(p), Students(s), Teacher(t) {}
}
```

+   1 Note keyword virtual here.
+   2 virtual inheritance.
+   3 virtual not needed here.
+   4 It is necessary to initialize all virtual base classes explicitly in multiply-derived classes, to resolve ambiguity about how they should be initialized.

After using virtual inheritance, an instance of GradTeachingFellow might look like Figure 22.6.

![](bbox=[0.35, 0.46, 0.65, 0.64])

# FIGURE 22.6 GradTeachingFellow--virtual

Each instance of a class that virtually inherits from another has a pointer (or a variable offset) to its virtual base class subobject. The virtual base class pointer is invisible to the programmer, and in general, not necessary to change.

With multiple inheritance, each virtual base class pointer points to the same object, effectively enabling the base class object to be shared among all of the derived-class "parts."

For any class with a virtual base among its base classes, a member initialization entry for that virtual base must appear in the member initialization for that class. Otherwise, the virtual base gets default initialization.