possesses all the attributes, properties, and methods of a Student, but its Credits property behaves differently.

```
class ScholarshipStudent : Student
{
    override public int Credits
    {
        set
        {
            credits = value;
            tuition = 0;
        }
    }
}
```

# Figure 10-10 The ScholarshipStudent class

In C#, you can use either new or override when defining a derived class member that has the same name as a base class member. When you write a statement such as ScholarshipStudent s1 = new ScholarshipStudent();, you will not notice the difference. However, if you use new when defining the derived class Credits property and write a statement such as Student s2 = new ScholarshipStudent(); (using Student as the type), then s2.Credits accesses the base class property. On the other hand, if you use override when defining Credits in the derived class, then s2.Credits uses the derived class property.

> If credits and tuition had been declared as private within the Student class, then ScholarshipStudent would not be able to use them.

In the child ScholarshipStudent class in Figure 10-10, the Credits property is declared with the override modifier (see shading) because it has the same header (that is, the same signature—the same name and parameter list) as a property in its parent class. The Credits property overrides and hides its counterpart in the parent class. (You could do the same thing with methods.) If you omit override, the program will still operate correctly, but you will receive a warning that you are hiding an inherited member with the same name in the base class. Using the keyword override eliminates the warning and makes your intentions clear. When you use the Name property with a ScholarshipStudent object, a program uses the parent class property Name; it is not hidden. However, when you use Credits to set a value for a ScholarshipStudent object, the program uses the new, overriding property from its own class.

> You are not required to override a virtual method in a derived class; a derived class can simply use the base class version. A base class member that is not hidden by the derived class is visible in the derived class.

Figure 10-11 shows a program that uses Student and ScholarshipStudent objects. Even though each object assigns the Credits property with the same number of credit hours (in the two shaded statements), the calculated tuition values are different because each object uses a different version of the Credits property. Figure 10-12 shows the execution of the program.