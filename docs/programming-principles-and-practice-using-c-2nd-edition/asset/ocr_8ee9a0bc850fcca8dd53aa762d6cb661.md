Basically, a *template* is a mechanism that allows a programmer to use types as parameters for a class or a function. The compiler then generates a specific class or function when we later provide specific types as arguments.

# 19.3.1 Types as template parameters

We want to make the element type a parameter to *vector*. So we take our *vector* and replace *double* with *T* where *T* is a parameter that can be given “values” such as *double*, *int*, *string*, *vector<Record>*, and *Window*. The C++ notation for introducing a type parameter *T* is the *template<typename T>* prefix, meaning “for all types *T*.” For example:

```
// an almost real vector of Ts:
template<typename T>
class vector {        // read "for all types T" (just like in math!)
    int sz;           // the size
    T* elem;          // a pointer to the elements
    int space;        // size + free space
public:
    vector() : sz(0), elem(nullptr), space(0) { }
    explicit vector(int s) : sz(s), elem(new T[s]), space(s)
    {                       // elements are initialized
        for (int i=0; i<sz; ++i) elem[i]=0;
    }
    vector(const vector&);    // copy constructor
    vector& operator=(const vector&);  // copy assignment
    vector(vector&&);         // move constructor
    vector& operator=(vector&&);  // move assignment
    ~vector() { delete[] elem; }    // destructor
    T& operator[](int n) { return elem[n]; }  // access: return reference
    const T& operator[](int n) const { return elem[n]; }
    int size() const { return sz; }     // the current size
    int capacity() const { return space; }
    void resize(int newsize);           // growth
    void push_back(const T& d);
    void reserve(int newalloc);
};
```