object is destroyed or goes out of scope. Another example of composition is when a class C contains a pointer to a D object, and the D object is created by the C constructor and destroyed by the C destructor.

The following program features modified versions of the above classes designed to illustrate aggregation, composition, and object lifetimes. Each class has a constructor to announce the creation of its objects and a destructor to announce their demise. The Person class has a static member

```
int Person :: objectCount = 0;
```

that is used to generate numbers assigned to Person objects as they are created. These numbers serve as a sort of universal personal identification number, much as social security numbers are used to identify people in the United States. The numbers are stored in an int field of the person and date classes, and are used to identify objects being created or destroyed. Each dateOfBirth object carries the same personID number as the Person object that contains it.

# Program 11-17