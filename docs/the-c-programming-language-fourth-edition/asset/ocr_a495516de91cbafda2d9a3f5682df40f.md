```
// uninitialized int

int* p2 = new int{}; // the int is initialized to 0

}
```

Constructors for built-in types are most often used for template arguments.
For example: template<class T>

```
struct Handle {

T* p;

Handle(T* pp = new T{}):p{pp} { }

// ...

};
```

```
Handle<int> px;

// will generate int {}
```

# Section 17.3.3

# Default Constructors

The generated int will be initialized to 0.

References and consts must be initialized (§7.7, §7.5). Therefore, a class containing such members cannot be default constructed unless the programmer supplies in-class member initializers (§17.4.4) or defines a default constructor that initializes them (§17.4.1). For example: int glob {9};

```
struct X {
```