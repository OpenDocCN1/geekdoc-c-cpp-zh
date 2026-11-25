A destructor is called whenever an object of its class is destroyed; that happens when names go out of scope, the program terminates, or delete is used on a pointer to an object. A constructor (some appropriate constructor) is invoked whenever an object of its class is created; that happens when a variable is initialized, when an object is created using new (except for built-in types), and whenever an object is copied.

But when does that happen? A good way to get a feel for that is to add print statements to constructors, assignment operations, and destructors and then just try. For example:

```
struct X { // simple test class
    int val;
    void out(const string& s, int nv)
    { cerr << s << " == " << val << " == " << nv << "\n"; }
    X() { out("X()", 0); val = 0; } // default constructor
    X(int v) { val=v; out("X(int)", v); }
    X(const X& x) :val=x.val, out("X(X&)", "x.val"); // copy constructor
    X& operator=(const X& a)
    { out("X=operator=", "a.val"); val=a.val; return *this; } // copy assignment
    ~X() { out("~X()", 0); } // destructor
};

```

Anything we do with this X will leave a trace that we can study. For example:

```
X glob(2); // a global variable
X copy(X a) { return a; }
X copy2(X a) { X aa = a; return aa; }
X& ref_to(X& a) { return a; }
X* make(int i) { X a(i); return new X(a); }
struct XX { X a; X b; };
int main()
{
    X loc(4); // local variable
    X loc2 (loc); // copy construction

```