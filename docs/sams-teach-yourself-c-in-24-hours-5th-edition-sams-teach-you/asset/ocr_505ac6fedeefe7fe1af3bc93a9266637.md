After you declare any functions virtual, you’ve paid most of the price of the v-table (although each entry does add a small memory overhead). At that point, you want the destructor to be virtual, and the assumption will be that all other functions probably will also be virtual. Take a long hard look at any nonvirtual functions, and be certain you understand why they are not virtual.

# Summary

Polymorphism enables the same interface to be implemented with different member functions in a set of classes related by inheritance.

This makes it possible for related objects to be used in the same manner, even if each object implements the behavior differently.

Polymorphism achieves an important goal in object-oriented programming by letting similar objects handle related functionality by reusing an interface.

# Q&A

Q. **Why not make all class functions virtual?**

A. There is overhead with the first virtual function in the creation of a v-table. After that, the overhead is trivial. Many C++ programmers feel that if one function is virtual, all others should be. Other programmers disagree, believing that there should always be a reason for what you do.

Q. **If a function someFunc() is virtual in a base class and is also overloaded so as to take either an integer or two integers, and the derived class overrides the form taking one integer, what is called when a pointer to a derived object calls the two-integer form?**

A. The overriding of the one int form hides the entire base class function; thus, you will get a compile error complaining that the function requires only one int.

Q. **What is the origin of “Rudolph the Red-Nosed Reindeer”?**

A. “Rudolph” began as a 1939 poem by Robert May, a 34-year- copywriter for the Montgomery Wards department store in Chicago. May’s boss wanted something to give children in the store, and it became so popular that five million copies were distributed in the ’30s and ’40s.