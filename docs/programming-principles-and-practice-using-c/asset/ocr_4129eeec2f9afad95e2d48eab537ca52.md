```
T* elem; // a pointer to the elements
int space; // size+free-space
public:
vector(): sz(0), elem(0), space(0) { }
vector(int s);
vector(const vector&); // copy constructor
vector& operator=(const vector&); // copy assignment
~vector() { delete[] elem; } // destructor
T& operator[](int n) { return elem[n]; } // access: return reference
const T& operator[](int n) const { return elem[n]; }
int size() const { return sz; } // the current size
int capacity() const { return space; }
void resize(int newsize); // growth
void push_back(const T& d);
void reserve(int newalloc);
};
```

That's just our vector of doubles from §19.2.6 with double replaced by the template parameter T. We can use this class template vector like this:

```
vector<double> vd; // T is double
vector<int> vi; // T is int
vector<double>* pvd; // T is double*
vector<vector<int>> vvi; // T is vector<int>, in which T is int
```

One way of thinking about what a compiler does when we use a template is that it generates the class with the actual type (the template argument) in place of the template parameter. For example, when the compiler sees vector<char> in the code, it (somewhere) generates something like this:

```
class vector_char {
int sz; // the size
char* elem; // a pointer to the elements
int space; // size+free-space
public:
vector_char();
vector_char(int s);
```