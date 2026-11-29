Is there worthwhile cost/benefit in a guideline recommendation specifying that initialization values corresponding to structure members always include a designator? Designators are not supported by C++ or C90, so such a recommendation would be C99 specific. The following are some of the potential benefits of using designators in the initialization lists of objects having a structure type:

+   • Removing the dependency between members and their corresponding initialization value. This benefit is only realized if the ordering of existing members changes (adding new members after the existing members does not change the existing dependencies). The possibility of developers writing code that contains dependencies on member ordering is appreciated by developers (and third-party library vendors) and the cost of changes to existing code (customer complaints) are factored into any consideration of changing structure member order. Experience shows that new members are usually added to the end of existing structure types.

+   • As a memory aid for the reader of the initializer. While comprehending an initializer readers have to process its components, while remembering information about their position within the being initialized. Having a designator visible provides a mechanism for readers to holding and refreshing information in the visuo-spatial sketch pad, freeing up other working memory resources for other tasks.

Given the existing practice of adding new members to the end of an existing structure type (the C++/C90 compatibility issue could be solved via the use of a macro) there does not appear to be sufficient benefit for a guideline recommending that designators always be used.

Initialization of objects having an array type involves a (potentially) large number of values of the same type. Experience shows that the value of many elements is often zero. Designators provide a method of reducing the number of zeroes that appear in the source. However, specifying the conditions under which there is a worthwhile cost/benefit for their usage is likely to involve a complex calculation. At the time of this writing there is insufficient experience with the use of this construct to know whether simple rules can be specified. For this reason no guideline recommendation is given.

In contrast, a designation causes the following initializer to begin initialization of the subobject described by the designator.

# Commentary

The designator explicitly specifies which member (of the current object) the initialization value refers to.

```
. int a[5] = { [2] = 3 };
```

# C90

Support for designations is new in C99.

# C++

Support for designations is new in C99, and is not available in C++

# Other Languages

Some languages (e.g., Ada) support an equivalent construct.

# Coding Guidelines

Some of the costs and benefits of using designators are discussed elsewhere.

Initialization then continues forward in order, beginning with the next subobject after that described by the designator.

# Commentary

The designation can be thought of as a “goto” within the current object. Once a designator has specified a member at which initialization is to occur, subsequent initializations continue from that point until another designator or the end of the type of the current object is reached.