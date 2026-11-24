
## Classes

This section summarizes the syntax and semantics associated with classes.

## Class Definition

A class definition consists of declaring the instance variables and methods in an interface section and defining the code for each method in an implementation section.

## Interface Section

### General Format:

```
@interface className : parentClass <protocol, ...>
{
    instanceVariableDeclarations
}
methodDeclaration
methodDeclaration
...
@end
```

The class className is declared with the parent class parentClass. If className also adopts one or more formal protocols, the protocol names are listed inside a pair of angular brackets after parentClass. In that case, the corresponding implementation section must contain definitions for all such methods in the listed protocols.

If the colon and parentClass are omitted, a new root class is declared.

## Instance Variable Declarations

The optional instanceVariableDeclarations section lists the type and name of each instance variable for the class. Each instance of className gets its own set of these variables, plus any variables inherited from parentClass. All such variables can be referenced directly by name either by instance methods defined in className or by any subclasses of className. If access has been restricted with an @private directive, subclasses cannot access the variables declared as such (refer to the section “Instance Variables”).

Class methods do not have access to instance variables.

## Property Declarations

### General Format:

```
@property (attributes) namelist;
```

This declares properties with the specified comma-separated list of attributes.

namelist is a comma-separated list of property names of a declared type:

```
(type) propertyName1, propertyName2, propertyName3, ...
```

An @property directive can appear anywhere inside the method declaration section for a class, protocol, or category.

### Table B.7 Property Attributes

| Attribute | Meaning |
|---|---|
| assign | Use simple assignment to set the value of the instance variable in the setter method. (This is a default attribute.) |
| copy | Use the copy method to set the value of the instance variable. |
| getter=name | Use name for the name of the getter method instead of propertyName, which is the default for the synthesized getter method. |
| nonatomic | The value from a synthesized getter method can be returned directly. If this attribute is not declared, then the accessor methods are atomic—meaning access to the instance variables is mutex-locked. This provides protection in a multithreaded environment by ensuring that the get or set operation runs in a single thread. Further, by default, in a nongarbage-collected environment, the synthesized getter method retains and autoreleases the property before its value is returned. |
| readonly | The property's value cannot be set. No setter method is expected from the compiler, nor will one be synthesized. (This is a default attribute.) |
| readwrite | The property's value can be retrieved and set. The compiler expects you to provide both getter and setter methods or will synthesize both methods if @synthesize is used. |
| retain | The property should be retained on assignment. This can only be specified for Objective-C types. |
| setter=name | Use name for the name of the setter method instead of setPropertyName, which is the default for the synthesized accessor method. |

You can only specify one of the attributes assign, copy, or retain. If you don't use garbage collection, then one of these attributes should be explicitly used; otherwise you will get a warning from the compiler. If you use garbage collection and you don't specify one of these three attributes, the default attribute, assign, will be used. In that case, the compiler gives a warning only if the class conforms to the NSCopying protocol (in which case you might want to copy and not assign the property).

If you use the copy attribute, the object's copy method will be used by the synthesized setter method. This results in an immutable copy. You must supply your own setter method if you need a mutable copy instead.

## Method Declaration

### General Format:

```
-(type) name1 : (type1) param1 name2 : (type2) param2, ...;
```

The method name1: is declared, which returns a value of type type and has formal parameters param1, param2, ..., paramN. param1 is declared to be of type type1, param2 is declared to be of type type2, and so on.

Any of the parameters after name1 (meaning name2...) can be omitted, in which case a colon is still used as a placeholder and becomes part of the method name (see the following example).

If the leading character is +, a class method is declared, but if it is -, an instance method is declared.

If the declared method is inherited from a parent class, the parent's definition is overridden by the new definition. In such a case, the method from the parent class can still be accessed by sending a message to super.

Class methods are invoked when a corresponding message is sent to a class object, whereas instance methods are invoked when a corresponding message is sent to an instance of the class. Class methods and instance methods can have the same name.

The same method name can also be used by different classes. The capability of objects from different classes to respond to the same named method is known as polymorphism.

If the method does not return a value, type is void. If the function returns an id value, type can be omitted, although specifying id as the return type is better programming practice.

If ... is used as the last (or only) parameter in the list, the method takes a variable number of arguments, as in

```
-(void) print: (NSString *) format, ...
{
    ...
}
```

As an example of a class declaration, the following interface declaration section declares a class called Fraction whose parent is NSObject:

```
@interface Fraction: NSObject
{
    int numerator, denominator;
}
+(Fraction *) newFract;
-(void) setInt: (int) n andDenominator: (int) d;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
@end
```

The Fraction class has two integer instance variables called numerator and denominator. It also has one class method called newFract, which returns a Fraction object. It has two instance methods called setTo: and setNumerator:andDenominator:, each of which takes two arguments and does not return a value. It also has two instance methods called numerator and denominator that take no arguments and return an int.

## Implementation Section

### General Format:

```
@implementation className;
methodDefinition
methodDefinition
...
@end
```

The class called className is defined. The parent class and instance variables are not typically redeclared in the implementation section (although they can be) because they have been previously declared in the interface section.

Unless the methods for a category are being implemented (see the section “Category Definition”), all the methods declared in the interface section must be defined in the implementation section. If one or more protocols were listed in the interface section, all the protocols’ methods must be defined—either implicitly through inheritance or explicitly by definition in the implementation section.

Each methodDefinition contains the code that will be executed when the method is invoked.

## Method Definition

### General Format:

```
mtype (returnType) name1 : (type1) param1 : name2 : (type2) param2, ... {
    variableDeclarations
    programStatement
    programStatement
    ...
    return expression;
}
```

The method name1:name2: ... is defined, which returns a value of type returnType and has formal parameters param1, param2, ... paramN. param1 is declared to be of type type1, param2 is declared to be of type type2, and so on. If mtype is +, a class method is defined; if mtype is -, an instance method is defined. This method declaration must be consistent with the corresponding method declaration from the interface section or from a previously defined protocol definition.
