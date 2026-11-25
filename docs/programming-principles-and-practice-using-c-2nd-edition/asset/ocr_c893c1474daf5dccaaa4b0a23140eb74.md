That's just our vector of doubles from §19.2.6 with double replaced by the template parameter T. We can use this class template vector like this:

```
vector<double> vd;          // T is double
vector<int> vi;             // T is int
vector<double*> vpd;        // T is double*
vector<vector<int>> vvi;    // T is vector<T>, in which T is int
```

One way of thinking about what a compiler does when we use a template is that it generates the class with the actual type (the template argument) in place of the template parameter. For example, when the compiler sees vector<char> in the code, it (somewhere) generates something like this:

```
class vector_char {
    int sz;                 // the size
    char* elem;             // a pointer to the elements
    int space;              // size + free space
public:
    vector_char() : sz(0), elem(nullptr), space(0) { }
    explicit vector_char(int s) : sz(s), elem(new char[s]), space(s)
    {                       // elements are initialized
        for (int i=0; i<sz; ++i) elem[i]=0;
    }
    vector_char(const vector_char&);          // copy constructor
    vector_char& operator=(const vector_char&); // copy-assignment
    vector_char(vector_char&&);               // move constructor
    vector_char& operator=(vector_char&&);    // move-assignment
    ~vector_char () ;                             // destructor
    char& operator[](int n) { return elem[n]; }   // access: return reference
    const char& operator[](int n) const { return elem[n]; } )
    int size() const;                             // the current size
    int capacity() const;
    void resize(int newsize);                     // growth
    void push_back(const char& d);
    void reserve(int newalloc);
};
```