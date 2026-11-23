```
public:
    Derived() : Base { 7 } { /* Other Derived's initialization ... */ }
});
```

The Derived constructor passes a fixed value (7) to the Base constructor. Of course, Derived could also pass a variable:

```
Derived::Derived(int i) : Base { i } { /* Other Derived's initialization ... */ }
```

Passing constructor arguments from the derived class to the base class is perfectly fine and quite normal. Passing data members, however, will not work. The code will compile, but remember that data members are not initialized until after the base class is constructed. If you pass a data member as an argument to the parent constructor, it will be uninitialized.

# Parent Destructors

Because destructors cannot take arguments, the language can always automatically call the destructor for parent classes. The order of destruction is conveniently the reverse of the order of construction:

+   1. The body of the class's destructor is called.
+   2. Any data members of the class are destroyed in the reverse order of their construction.
+   3. The parent class, if any, is destructed.

Again, these rules apply recursively. The lowest member of the chain is always destructed first. The following code adds destructors to the earlier example. The destructors are all declared virtual! If executed, this code outputs "123321".

```
class Something
{
    public:
        Something() { print("2"); }
        virtual ~Something() { print("2"); }
};

class Base
{
    public:
        Base() { print("1"); }
        virtual ~Base() { print("1"); }
};

class Derived : public Base
{
    public:
        Derived() { print("3"); }
        virtual ~Derived() override { print("3"); }
    private:
        Something m_dataMember;
};
```