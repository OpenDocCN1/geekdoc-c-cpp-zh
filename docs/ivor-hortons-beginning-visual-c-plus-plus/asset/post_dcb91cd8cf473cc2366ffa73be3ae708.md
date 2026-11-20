
values->AddBefore(node, 19.9);
values->AddAfter(values->Find(30.0, 30.1);

// Sum the contents of the linked list again
sumd = 0.0;
for each(double v in values)
  sumd += v;

Console::WriteLine(L"Total after adding values = {0}", sumd);

// Using Dictionary<K,V>
Console::WriteLine(L"Creating a Dictionary<K,V> of name/number pairs:");
Dictionary<Name^, Name^>^ phonebook =
  gcnew Dictionary<Name^, PhoneNumber^>;
// Add name/number pairs to dictionary
Name^ name = gcnew Name("Jim", "Jones");
PhoneNumber^ number = gcnew PhoneNumber(914, 316, 2233);
phonebook->Add(name, number);
phonebook->Add(gcnew Name("Fred", "Fong"), gcnew PhoneNumber(123,234,3456));
phonebook->Add(gcnew Name("Janet", "Smith"), gcnew PhoneNumber(515,224,6864));
// List all numbers
Console::WriteLine(L"List all the numbers:");
for each(PhoneNumber^ number in phonebook->Values)
  Console::WriteLine(number);
// List names and numbers
Console::WriteLine(L"Access the keys to list all name/number pairs:");
for each(Name^ name in phonebook->Keys)
  Console::WriteLine(L"{0} : {1}", name, phonebook[name]);

return 0;
}
```

The output from this example should be as follows:

```
Creating a List<int> of integers:
Total = 1000000

Creating a LinkedList<double> of double values:
Total = 1248750
Total after adding values = 1248800

Creating a Dictionary<K,V> of name/number pairs:
List all the numbers:
914 316 2233
123 234 3456
515 224 6864
Access the keys to list all name/number pairs:
Jim Jones : 914 316 2233
Fred Fong : 123 234 3456
Janet Smith : 515 224 6864
```

## How It Works

Note the using namespace directive for the System::Collections::Generic namespace; this is essential when you want to use the generic collections classes without specifying fully qualified class names.

The first block of code in main() uses the List<> collection using the code from the previous section. It creates a class that stores integers in a list and then stores 1000 values in it. The loop that sums the contents of the list uses the default indexed property to retrieve the values. This could also be written as a for each loop. Don't forget — the default indexed property only accesses items already in the list. You can change the value of an existing item using the default indexed property, but you cannot add new items this way. To add an item to the end of the list, you use the Add() function; you can also use the Insert() function to insert an item at a given index position.

The next block of code in main() demonstrates the use of the LinkedList<> collection to store values of type double. Values of type double are added to the end of the linked list using the AddLast() function in a for each loop. Values are retrieved and summed in a for each loop. Note that there is no default indexed property for accessing items in a linked list. The code also shows the use of the Find() and AddBefore() and AddAfter() functions to add new elements at a specific position in the linked list.

The last block of code in main() shows a Dictionary<> collection being used to store phone numbers with names as keys. The Name and PhoneNumber classes implement an override of the inherited ToString() function to enable the Console::WriteLine() function to output suitable representations of objects of these types. Three name/number pairs are added to the phonebook dictionary. The code then lists the numbers in the dictionary by using a for each loop to iterate over the values contained in the collection object that are returned by the Values property for phonebook. The last loop iterates over the names in the collection returned by the Keys property and uses the default indexed property for phonebook to access the values. No try block is necessary here because you are certain that all the keys in the Keys collection are present in the dictionary — if they are not, there's a serious problem with the implementation of the Dictionary<> generic class!

## EXERCISES

You can download the source code for the examples in the book and the solutions to the following exercises from www.wrox.com.

### 1. What's wrong with the following code?

```
class CBadClass
{
private:
    int len;
    char * p;
public:
    CBadClass(const char* str): p(str), len(strlen(p)) {}
    CBadClass() {}
};
```

### 2. Suppose you have a class CBird, as follows, that you want to use as a base class for deriving a hierarchy of bird classes:

```
class CBird
{
protected:
    int wingSpan;
    int eggsSize;
    int airSpeed;
    int altitude;
public:
    virtual void fly() { altitude = 100; }
};
```

Is it reasonable to create a CHawk by deriving from CBird? How about a COstrich? Justify your answers. Derive an avian hierarchy that can cope with both of these birds.

### 3. Given the following class,

```
class CBase
{
protected:
    int m_anInt;
public:
    CBase(int n): m_anInt(n) { cout << "Base constructor\n"; }
    virtual void Print() const = 0;
};
```

what sort of class is CBase and why? Derive a class from CBase that sets its inherited integer value, m_anInt, when constructed, and prints it on request. Write a test program to verify that your class is correct.

### 4. A binary tree is a structure made up of nodes, where each node contains a pointer to a “left” node and a pointer to a “right” node plus a data item, as shown in Figure 9-6.

![](img/285328c3dc38864544b261ce1963585c_681_0.png)

FIGURE 9-6
An Ordered Binary Tree

The tree starts with a root node, and this is the starting point for accessing the nodes in the tree. Either or both pointers in a node can be null. Figure 9-6 shows an ordered binary tree, which is a tree organized so that the value of each node is always greater than or equal to the value of the left node and less than or equal to the value of the right node.

Define a native C++ class to define an ordered binary tree that stores integer values. You also need to define a Node class, but that can be an inner class to the BinaryTree class. Write a program to test the operation of your BinaryTree class by storing an arbitrary sequence of integers in it and retrieving and outputting them in ascending sequence.

Hint: Don't be afraid to use recursion.

- 5. Implement Exercise 4 as a CLR program. If you did not manage to complete Exercise 4, look at the solution in the download and use that as a guide to doing this exercise.

- 6. Define a generic BinaryTree class for any type that implements the IComparable interface class, and demonstrate its operation by using instances of the generic class to store and retrieve first a number of random integers, and then the elements of the following array:

```
array<String>^ words = {L"Success", L"is", L"the", L"ability", L"to",
L"go", L"from", L"failure", L"one", L"failure", L"to",
L"another", L"with", L"no", L"loss", L"of",
L"enthusiasm"};
```

Write the values retrieved from the binary tree to the command line.

## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Inherited members of a class | A derived class inherits all the members of a base class except for constructors, the destructor, and the overloaded assignment operator. |
| Accessibility of inherited members of a class | Members of a base class declared as private in the base class are not accessible in any derived class. To obtain the effect of the keyword private but allow access in a derived class, you should use the keyword protected in place of private. |
| Access specifiers for a base class | A base class can be specified for a derived class with the keyword public, private, or protected. If none is specified, the default is private. Depending on the keyword specified for a base, the access level of the inherited members may be modified. |
| Constructors in derived classes | If you write a derived class constructor, you must arrange for data members of the base class to be initialized properly, as well as those of the derived class. |
| Virtual functions | A function in a base class may be declared as virtual. This allows other definitions of the function appearing in derived classes to be selected at execution time, depending on the type of object for which the function call is made. |
| Virtual destructors | You should declare the destructor in a native C++ base class that contains a virtual function as virtual. This ensures correct selection of a destructor for dynamically-created derived class objects. |
| friend classes | A native C++ class may be designated as a friend of another class. In this case, all the function members of the friend class may access all the members of the other class. If class A is a friend of B, class B is not a friend of A unless it has been declared as such. |
| Pure virtual functions | A virtual function in a native C++ base class can be specified as pure by placing = 0 at the end of the function declaration. The class then is an abstract class for which no objects can be created. In any derived class, all the pure virtual functions must be defined; if not, it, too, becomes an abstract class. |
| Derived classes in C++/CLI | A C++/CLI reference class can be derived from another reference class. Value classes cannot be derived classes. |
| Interface classes | An interface class declares a set of public functions that represent a specific capability that can be implemented by a reference class or value class. An interface class can contain public functions, events, and properties. An interface can also define static data members, functions, events, and properties, and these are inherited in a class that implements the interface. |
