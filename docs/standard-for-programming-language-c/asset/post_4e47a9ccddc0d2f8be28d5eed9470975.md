
```
double& rrd = 2; // rrd refers to temporary with value 2.0
const volatile int cvi = 1;
const int& r2 = cvi; // error: cv-qualifier dropped
struct A { operator volatile int&&() { } a; };
int&& r3 = a; // error: cv-qualifier dropped
// from result of conversion function
double d2 = 1.0;
double& rrd2 = d2; // error: initializer is value of related type
struct X { operator int&() { }; };
int& rri2 = X(); // error: result of conversion function is value of related type
int i3 = 2;
double&& rrd3 = i3; // rrd3 refers to temporary with value 2.0
— end example]
```

In all cases except the last (i.e., implicitly converting the initializer expression to the underlying type of the reference), the reference is said to bind directly to the initializer expression.

[ Note: 12.2 describes the lifetime of temporaries bound to references. — end note ]

## 8.6.4 List-initialization [decl.init.list]

1 List-initialization is initialization of an object or reference from a braced-init-list. Such an initializer is called an initializer list, and the comma-separated initializer-clauses of the list are called the elements of the initializer list. An initializer list may be empty. List-initialization can occur in direct-initialization or copy-initialization contexts; list-initialization in a direct-initialization context is called direct-list-initialization and list-initialization in a copy-initialization context is called copy-list-initialization. [ Note: List-initialization can be used

- (1.1) — as the initializer in a variable definition (8.6)
- (1.2) — as the initializer in a new-expression (5.3.4)
- (1.3) — in a return statement (6.6.3)
- (1.4) — as a for-range-initializer (6.5)
- (1.5) — as a function argument (5.2.2)
- (1.6) — as a subscript (5.2.1)
- (1.7) — as an argument to a constructor invocation (8.6, 5.2.3)
- (1.8) — as an initializer for a non-static data member (9.2)
- (1.9) — in a mem-initializer (12.6.2)
- (1.10) — on the right-hand side of an assignment (5.18)

[Example:
```
int a = {};
std::complex<double> z{1,2};
new std::vector<std::string>{"once", "upon", "a", "time"}; // 4 string elements
f( {"Nicolai", "Annemarie"} ); // pass list of two elements
return {"Norah" }; // return list of one element
int* e = {}; // initialization to zero / null pointer
int x = double{1}; // explicitly construct a double
std::map<std::string,int> anim = { {"bear",4}, {"cassowary",2}, {"tiger",7} };
— end example] — end note]
```

2 A constructor is an initializer-list constructor if its first parameter is of type std::initializer_list<E> or reference to possibly cv-qualified std::initializer_list<E> for some type E, and either there are no other parameters or else all other parameters have default arguments (8.3.6). [ Note: Initializer-list constructors are favored over other constructors in list-initialization (13.3.1.7). Passing an initializer list as the argument to the constructor template template<class T> C(T) of a class C does not create an initializer-list constructor, because an initializer list argument causes the corresponding parameter to be a non-deduced context (14.8.2.1). — end note ] The template std::initializer_list is not predefined; if the header <initializer_list> is not included prior to a use of std::initializer_list — even an implicit use in which the type is not named (7.1.7.4) — the program is ill-formed.

3 List-initialization of an object or reference of type T is defined as follows:

- (3.1) — If T is an aggregate class and the initializer list has a single element of type cv U, where U is T or a class derived from T, the object is initialized from that element (by copy-initialization for copy-list-initialization, or by direct-initialization for direct-list-initialization).

- (3.2) — Otherwise, if T is a character array and the initializer list has a single element that is an appropriately-typed string literal (8.6.2), initialization is performed as described in that section.

- (3.3) — Otherwise, if T is an aggregate, aggregate initialization is performed (8.6.1).

[ Example:
```
double ad[] = { 1, 2.0 };		// OK
int a1[] = { 1, 2.0 };		// error: narrowing

struct S2 {
    int n1;
    double m2, m3;
};
S2 s21 = { 1, 2, 3.0 };		// OK
S2 s22 { 1.0, 2, 3 };		// error: narrowing
S2 s23 { };			// OK: default to 0,0,0
— end example ]
```

- (3.4) — Otherwise, if the initializer list has no elements and T is a class type with a default constructor, the object is value-initialized.

- (3.5) — Otherwise, if T is a specialization of std::initializer_list<E>, the object is constructed as described below.

- (3.6) — Otherwise, if T is a class type, constructors are considered. The applicable constructors are enumerated and the best one is chosen through overload resolution (13.3, 13.3.1.7). If a narrowing conversion (see below) is required to convert any of the arguments, the program is ill-formed.

[ Example:
```
struct S {
    S(std::initializer_list<double>);	// #1
    S(std::initializer_list<int>);	// #2
    S();					// #3
    // ...
};
S s1 = { 1.0, 2.0, 3.0 };	// invoke #1
S s2 = { 1, 2, 3 };		// invoke #2
S s3 = { };			// invoke #3
— end example ]
```

[Example:
```
struct Map {
    Map(std::initializer_list<std::pair<std::string,int>>);
};
Map ship = {{"Sophie",14}, {"Surprise",28}};
— end example]
```

- (3.7) — Otherwise, if the initializer list has a single element of type E and either T is not a reference type or its referenced type is reference-related to E, the object or reference is initialized from that element (by copy-initialization for copy-list-initialization, or by direct-initialization for direct-list-initialization); if a narrowing conversion (see below) is required to convert the element to T, the program is ill-formed.

[Example:
```
int x1 {2};                     // OK
int x2 (2.0);                   // error: narrowing
— end example]
```

- (3.8) — Otherwise, if T is a reference type, a prvalue of the type referenced by T is generated. The prvalue initializes its result object by copy-list-initialization or direct-list-initialization, depending on the kind of initialization for the reference. The prvalue is then used to direct-initialize the reference. [Note: As usual, the binding will fail and the program is ill-formed if the reference type is an lvalue reference to a non-const type. — end note]

[Example:
```
struct S {
  S(std::initializer_list<double>); // #1
  S(const std::string&);            // #2
  // ...
};

const S& r1 = { 1, 2, 3.0 };        // OK: invoke #1
const S& r2 = { "Spinach" };        // OK: invoke #2
S& r3 = { 1, 2, 3 };                // error: initializer is not an lvalue
const int& i1 = { 1 };              // OK
const int& i2 = { 1.1 };            // error: narrowing
const int (&iar)[2] = { 1, 2 };     // OK: iar is bound to temporary array
— end example]
```

- (3.9) — Otherwise, if T is an enumeration with a fixed underlying type (7.2), the initializer-list has a single element v, and the initialization is direct-list-initialization, the object is initialized with the value T(v) (5.2.3); if a narrowing conversion is required to convert v to the underlying type of T, the program is ill-formed.

[Example:
```
enum byte : unsigned char { };
byte b { 42 };                    // OK
byte c = { 42 };        // error
byte d = byte{ 42 };    // OK: same value as b
byte e = { -1 };        // error

struct A { byte b; };
A a1 = { { 42 } };      // error
A a2 = { byte{ 42 } };  // OK

void f(byte);
f({ 42 });              // error

enum class Handle : uint32_t { Invalid = 0 };
Handle h { 42 };        // OK

— end example]
```

- (3.10) — Otherwise, if the initializer list has no elements, the object is value-initialized.

[ Example:
```
int** pp = 0;             // initialized to null pointer
— end example]
```

- (3.11) — Otherwise, the program is ill-formed.

[ Example:
```
struct A { int i; int j; };
A a1 { 1, 2 };          // aggregate initialization
A a2 { 1, 2 };          // error: narrowing
struct B {
B(std::initializer_list<int>);
};
B b1 { 1, 2 };          // creates initializer_list<int> and calls constructor
B b2 { 1, 2.0 };        // error: narrowing
struct C {
C(int i, double j);
};
C c1 = { 1, 2.2 };      // calls constructor with arguments (1, 2.2)
C c2 = { 1.1, 2 };      // error: narrowing

int j { 1 };            // initialize to 1
int k {};               // initialize to 0
— end example]
```

4 Within the initializer-list of a braced-init-list, the initializer-clauses, including any that result from pack expansions (14.5.3), are evaluated in the order in which they appear. That is, every value computation and side effect associated with a given initializer-clause is sequenced before every value computation and side effect associated with any initializer-clause that follows it in the comma-separated list of the initializer-list. [Note: This evaluation ordering holds regardless of the semantics of the initialization; for example, it applies when the elements of the initializer-list are interpreted as arguments of a constructor call, even though ordinarily there are no sequencing constraints on the arguments of a call. — end note]

5 An object of type std::initializer_list<E> is constructed from an initializer list as if the implementation generated and materialized (4.4) a prvalue of type "array of N const E", where N is the number of elements in the initializer list. Each element of that array is copy-initialized with the corresponding element of the initializer list, and the std::initializer_list<E> object is constructed to refer to that array. [Note: A constructor or conversion function selected for the copy shall be accessible (Clause 11) in the context of
