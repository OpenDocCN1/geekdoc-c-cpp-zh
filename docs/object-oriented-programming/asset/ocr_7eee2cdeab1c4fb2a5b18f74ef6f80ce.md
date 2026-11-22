```
Distance a1;
cout<<"Enter length in meters"<<endl;
cin>>a1.x;
cout<<"Distance in kilometers is:"<<a1.convertToKM(a1.x)<<endl;
};
```

```
int main()
{
Length len;
len.display();
return 0;
}
```

Output:

Enter length in meters
3477
Distance in kilometers is:3

In Listing 60, the Length class is a friend class of the Distance class. Therefore, all the members of the Distance class can be accessed from the Length class as shown in the output of Listing 60.

> An important property of a friend function and a friend class is that they are not transitive. The name of a friend is not considered a friend unless explicitly specified.

Let's understand the concept of inheritance, base, and derived classes in the next section.

# ## 2.7 Working with Base and Derived Classes

A class that inherits or derives the features from another class is called a **derived class** or **sub class** and the class from which it is derived is called a **base class** or **super class**. The base class is also called a super class, and a derived class is called a subclass.

Inheritance enables you to reuse the code of an existing program in a new C++ program. You can also modify the code of the existing program if the program does not fulfill the requirements of the new project.

In C++, when a class is derived from a base class, the base class is specified by using an access specifier, which is any one of the following keywords:

+   - public
+   - protected
+   - private

On the basis of access specifiers, there are exactly three types of derivation in C++, which includes private derivation, protected derivation, and public derivation. An access specifier appears before the name of a base class and applies only to that base class. Access specifiers control the accessibility or visibility of the members of the base class in the derived classes. If the name of the base class is specified by using the **virtual** keyword, the base class is referred to as a virtual base class. You can also inherit a class from multiple base classes, separated by commas. This type of inheritance is known as multiple inheritance.