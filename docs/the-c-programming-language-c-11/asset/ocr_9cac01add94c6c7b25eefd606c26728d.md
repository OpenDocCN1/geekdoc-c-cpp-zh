fortunate that **U** won't compile. When needed, a user can define a class containing a **union** that properly handles **union** members with constructors, destructors, and assignments (§8.3.2). If desired, such a class can also prevent the error of writing one member and then reading another. It is possible to specify an in-class initializer for at most one member. If so, this initializer will be used for default initialization. For example:

```
```cpp
union U2 {
    int i;
    const char* p {""};
};

U2 x1; // default initialized to x1.p == ""
U2 x2 (7); // x2.a == 7
```
```

# ### 8.3.2 Anonymous unions

To see how we can write a class that overcomes the problems with misuse of a **union**, consider a variant of **Entry** (§8.3):

```
```cpp
class Entry { // two alternative representations represented as a union
    private:
        enum class Tag { number, text };
        Tag type; // discriminant

        union { // representation
            int i;
            string s; // string has default constructor, copy operations, and destructor
        };
    public:
        struct Bad_entry {}; // used for exceptions

        string name;

        ~Entry2();
        Entry2& operator=(const Entry2&); // necessary because of the string variant
        Entry2(const Entry2&);
        // ...

        int number() const;
        string text() const;

        void set_number(int n);
        void set_text(const string&);
        // ...
};
```
```

I'm not a fan of get/set functions, but in this case we really need to perform a nontrivial user-specified action on each access. I chose to name the “get” function after the value and use the **set_** prefix for the “set” function. That happens to be my favorite among the many naming conventions.