

presidents via instantiation of multiple objects:

```
President One, Two, Three;
```

Individually, these objects are non-copyable, thanks to the `private` copy constructors, but what you ideally need is a `President` class that has one, and only one, real-world manifestation; that is, you need to have only one object, and creation of additional ones needs to be prohibited. Welcome to the concept of a singleton class that uses private constructors, a private assignment operator, and a static instance member to create this (controversially) powerful pattern.

### Tip

When the keyword `static` is used on a class's data member, it ensures that the member is shared across all instances.

When `static` is used on a method, the method is shared across all instances of the class.

When `static` is used on a local variable declared within the scope of a function, it ensures that the variable retains its value between function calls.

The keyword `static` is an essential ingredient in creating a singleton class, as demonstrated in Listing 9.10.

### Input

### Listing 9.10 A Singleton Class `President` That Prohibits Copying, Assignment, and Multiple Instance Creation

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class President
5: {
6: private:
7:     President() {}; // private default constructor
8:     President(const President&); // private copy constructor
9:     const President& operator=(const President&); // assignment operator;
10:
11:     string name;
12:
13: public:
14:     static President& GetInstance()
15: {
16: // static objects are constructed only once
17: static President onlyInstance;
18: return onlyInstance;
19: }
20:
21: string GetName()
22: {
23: return name;
24: }
25: void SetName(string InputName)
26: {
27: name = InputName;
28: }
29: int main()
30: {
31: President& onlyPresident = President::GetInstance();
32: onlyPresident.SetName("Abraham Lincoln");
33:
34: // uncomment lines to see how compile failures prohibit duplicates
35: // President second; // cannot access constructor
36: // President* third= new President(); // cannot access constructor
37: // President fourth = onlyPresident; // cannot access copy constructor
38: // onlyPresident = President::GetInstance(); // cannot access operator
39: cout << "The name of the President is: ";
40: cout << President::GetInstance().GetName() << endl;
41:
42: return 0;
43: }
```

### Output

The name of the President is: Abraham Lincoln

### Analysis

Take a quick look at main() in Lines 28 through 43. A host of commented lines show all the combinations possible in creating new instances or copies of a President class that won't compile. Let's analyze them one by one. Lines 34 and 35 try object creation on the stack and free store, respectively, using the default constructor, which is unavailable because it's private, as declared in Line 7:

```
34: // President second; // cannot access constructor
35: // President* third= new President(); // cannot access constructor
```

Line 36 is an attempt at creating a copy of an existing object via the copy constructor (as assignment at creation time invokes the copy constructor), which is unavailable in `main()` because it is declared `private` in Line 8:

```
36: // President fourth = onlyPresident; // cannot access copy constructor
```

Line 37 makes an attempt at creating a copy via assignment, which does not work as the assignment operator is declared `private` in Line 9:

```
37: // onlyPresident = President::GetInstance(); // cannot access operator
```

Therefore, `main()` can never create an instance of the class `President`, and the only option left is attempted in Line 30, which uses the static function `GetInstance()` to get an instance of the class `President`. Because `GetInstance()` is a static member, it is like a global function that can be invoked without having an object as a handle. `GetInstance()`, implemented in Lines 14 through 19, uses the static variable `onlyPresident` to ensure that there is one and only one instance of the class `President` created. To understand this better, imagine that Line 17 is executed only once (static initialization), and hence `GetInstance()` returns the only available instance of the class `President`, regardless of how often `President::GetInstance()` is invoked.

### Caution

> Use the singleton pattern only where absolutely necessary, keeping future growth of the application and its features in perspective. Note that its very feature of restricting creation of multiple instances can become an architectural bottleneck when a use case comes up that requires multiple instances of the class.

> For example, if your project were to change from modeling a nation to modeling the United Nations, which currently includes 193 member nations, each with its own president, clearly you would have an architectural problem if you used the singleton class `President`, which permits the existence of only one instance.

## A Class That Prohibits Instantiation on the Stack

As explained in Lesson 7, the stack is a last-in, first-out (LIFO) setup in memory that is used to house variables local to a function. Space on the stack is often limited. If you are writing a database that may contain terabytes of data in its internal structures, you might want to ensure that a client of this class cannot instantiate it on the stack; instead, you would want to force it to create instances only on the free store. The key to ensuring this is declaring the destructor `private`:

```
class MonsterDB
{
private:
    ~MonsterDB(); // private destructor
    //... members that consume a huge amount of data
};
```

Declaring a private destructor ensures that you are not allowed to create an instance like this:

```
int main()
{
    MonsterDB myDatabase; // compile error
    // ... more code
    return 0;
}
```

This instance, if successfully constructed, would be on the stack. All objects on the stack get popped when the stack is unwound, and therefore the compiler would need to compile and invoke the destructor ~MonsterDB(), at the end of main(). However, this destructor is private and therefore inaccessible, resulting in a compile failure.

A private destructor would not stop you from instantiating on the free store using new because such instances are not automatically destructed:

```
int main()
{
    MonsterDB* myDatabase = new MonsterDB(); // no error
    // ... more code
    return 0;
}
```

Do you see the memory leak here? Because the destructor is not accessible from main(), you cannot do a delete, either. The class MonsterDB needs to provide a public static member function that destroys the instance. (A class member would have access to the private destructor.) See Listing 9.11.

### Input

### Listing 9.11 A Database Class MonsterDB That Allows Object Creation Only on the Free Store (Using new)

```
0: #include <iostream>
1: using namespace std;
2:
3: class MonsterDB
4: {
5: private:
6:     ~MonsterDB() {}; // private destructor prevents instances on stack
7:
8: public:
9:     static void DestroyInstance(MonsterDB* pInstance)
10:     {
11:         delete pInstance; // member can invoke private destructor
12:     }
13:
14:     void DoSomething() {} // sample empty member method
15: };
16:
17: int main()
18: {
19:     MonsterDB* myDB = new MonsterDB(); // on free store
20:     myDB->DoSomething();
21:
22:     // uncomment next line to see compile failure
23:     // delete myDB; // private destructor cannot be invoked
24:
25:     // use static member to release memory
26:     MonsterDB::DestroyInstance(myDB);
27:
28:     return 0;
29: }
```

### Output

The code snippet produces no output.

### Analysis

The purpose of the code is just to demonstrate the programming of a class that prohibits instance creation on the stack. A private destructor, as shown in Line 6, is key. The static function DestroyInstance() in Lines 9 through 12 is required for memory deallocation because main() cannot invoke delete on myDB. You can test this by uncommenting Line 23.

## Using Constructors to Convert Types

Earlier in this lesson, you learned that constructors can be overloaded—that is, take one or more parameters. Overloading is often used to convert one type to another. Let's consider the class Human, which features an overloaded constructor that accepts an integer:

```
class Human
{
int age;
public:
Human(int humansAge): age(humansAge) {}
};
```

