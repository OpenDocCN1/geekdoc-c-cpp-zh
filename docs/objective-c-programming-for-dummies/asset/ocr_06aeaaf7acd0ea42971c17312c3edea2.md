Then you subtract that amount from the budget to simulate a charge transaction:

```
budget -= euroTransaction;
```

You can find the completed project at the website in the Example 5A folder, which is in the Chapter 5 folder.

# Defining and Declaring Data Structures

The budget-tracking system covered in the preceding section gives you a starting point for writing a program that does something more or less useful. In this section, I cover data structures, which are data elements grouped together under one name, and show you how to use them in your program.

You can declare the built-in data types as variables. But what about those situations when the data you need to work with, or, on, is really more than one variable -- it is a logical collection of variables that hang out together because they have some relationship to each other. For example, the data I used in the preceding example is all related to each other and provides the data needed for this whole idea of budgeting:

```
float exchangeRate;
double budget;
double euroTransaction;
```

Another example is an address book, where you would want all the information about a person grouped in a single entity. You can easily do that by using a data structure (struct). Data structures are defined in Objective-C, using the following syntax:

```
struct structName {
    type member1Name;
    type member2Name;
    ...
};
```

A struct tells the compiler that this is a data structure. structName is a name for the structure type -- when you define a struct, you are actually defining a new data type that can be used just like the built-in types such as int and double. Within the braces { } is a list of the variables that are included in this struct, which are called members, each one specified with a type and a valid identifier as its name. And, yes, structures can have other structures as members, although a structure can't be a member of itself.