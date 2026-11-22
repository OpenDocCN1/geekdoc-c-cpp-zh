@synthesize is a convenience directive that tells the compiler to generate getter and setter methods for the property. The part after the = sign is used as the instance variable (i.e. private member) for the property, which means we can use _name to access the name property inside of Person.m. For example, try changing the sayHelloToName method to:

```
- (void)sayHelloToName:(NSString *)aName {
    NSLog(@"Hello %@, my name is %@.", aName, __name);
}
```

By default, the getter method name is the same as the property name, and the setter has set prepended to the capitalized property name. So, we can dynamically set our Person object's name by changing main.m to the following:

```
Person *somePerson = [[Person alloc] init];
[somePerson setName:@"HAL 9000"];
[somePerson sayHelloToName:@"Bill"];
```

Running your program should now produce Hello Bill, my name is HAL 9000.

# Summary

This chapter presented the basic components of an Objective-C class. We learned how to separate classes into interface (.h) and implementation files (.m), instantiate objects, define and call methods, and declare properties. Hopefully, you're feeling a little bit more comfortable with Objective-C's square bracket notation and other syntactic quirks.

Remember that this chapter was designed to be a quick introduction to Objective-C's OOP constructs, not an in-depth discussion of each component. In the upcoming chapters, we'll take a more detailed look at data types, property declarations, method definitions, as well as the common design patterns of Objective-C programs.