```
printIn("I can access base class data member m_protectedInt.");
printIn("Its value is {}", m_protectedInt);
printIn("The value of m_privateInt is {}", m_privateInt); // Error!
}
```

The private access specifier gives you control over how a potential derived class could interact with your class.

Chapter 4, “Designing Professional C++ Programs,” gives the following rule: all data members should be private; provide public getters and setters if you want to provide access to data members from outside the class. This rule can now be extended to include the protected access specifier.

> WARNING All data members should be private. Provide public getters and setters if you want to provide access to data members from outside the class and provide protected getters and setters if you want only derived classes to access them.

The reason to make data members private by default is that this provides the highest level of encapsulation. This means that you can change how you represent your data while keeping the public and protected interfaces unchanged. Additionally, without giving direct access to data members, you can easily add checks on the input data in your public and protected setters. Member functions should also be private by default. Only make those member functions public that are designed to be public and make member functions protected if you want only derived classes to have access to them.

> NOTE From the perspective of a derived class, all public and protected data members and member functions from the base class are available for use.

The following table summarizes the meaning of all three access specifiers:

| ACCESS SPECIFIER | MEANING | WHEN TO USE |
|---|---|---|
| public | Any code can call a public member function or access a public data member of an object. | Behaviors (member functions) that you want clients to use. Access member functions (getters and setters) for private and protected data members. |
| protected | Any member function of the class can call protected member functions and access protected data members. Member functions of derived classes can access protected members of a base class. | “Helper” member functions that you do not want clients to use. |