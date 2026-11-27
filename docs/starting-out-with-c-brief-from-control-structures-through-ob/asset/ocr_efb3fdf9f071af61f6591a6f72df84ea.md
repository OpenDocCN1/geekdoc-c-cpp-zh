```
// Destructor
virtual ~Animal()
{
    cout << "Animal destructor executing.\n";
};

// The Dog class is derived from Animal
class Dog : public Animal
{
public:
    // Constructor
    Dog() : Animal()
    {
        cout << "Dog constructor executing.\n";
    }

    // Destructor
    ~Dog()
    {
        { cout << "Dog destructor executing.\n"; }
    };

/******************************************************************
// main function
* /

int main()
{
    // Create a Dog object, referenced by an
    // Animal pointer.
    Animal *myAnimal = new Dog;

    // Delete the dog object.
    delete myAnimal;
    return 0;
}
```

# Program Output

Animal constructor executing.
Dog constructor executing.
Dog destructor executing.
Animal destructor executing.

The only thing that is changed in this program is that the Animal class destructor is declared virtual in line 13. As a result, the destructor is dynamically bound at runtime. When the dog object is destroyed, both the Animal and Dog destructors execute.

A good programming practice to follow is that any class that has a virtual member function should also have a virtual destructor. If the class doesn't require a destructor, it should have a virtual destructor that performs no statements. Remember, when a base class function is declared virtual, all overriding versions of the function in derived classes automatically become virtual. Including a virtual destructor in a base class, even one that does nothing, will ensure that any derived class destructors will also be virtual.