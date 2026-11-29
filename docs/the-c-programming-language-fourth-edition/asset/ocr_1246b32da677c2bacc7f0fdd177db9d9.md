# private:

The access control is applied uniformly to names. What a name refers to does not affect the control of its use. This means that we can have **private** member functions, types, constants, etc., as well as **private** data members. For example, an efficient nonintrusive list class often requires data structures to keep track of elements. A list is *nonintrusive* if it does not require modification to its elements (e.g., by requiring element types to have link fields). The information and data structures used to ptg10564057

organize the list can be kept private:

```
template<class T>

class List {
public:

void insert(T);

T get();

// ...

private:

struct Link { T val; Link* next; };

struct Chunk {

enum { chunk_siz e = 15 };

Link v[chunk_siz e];

Chunk* next;

};
};
```

Section 20.5