```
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

Do you see the memory leak here? Because the destructor is not accessible from main(), you cannot do a delete, either. The class MonsterDB needs to support is a public static member function that destroys the instance. (A class member would have access to the private destructor.) See Listing 9.11.

# Input

# Listing 9.11 A Database Class MonsterDB That Allows Object Creation Only on the Free Store (Using new)

```
0: #include <iostream>
1: using namespace std;
2:
3: class MonsterDB
4: {
5: private:
6:     ~MonsterDB() {}; // private destructor prevents instances on stack
```