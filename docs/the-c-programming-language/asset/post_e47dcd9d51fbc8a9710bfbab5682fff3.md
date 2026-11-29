
## 20.5 Access Control

A member of a class can be **private**, **protected**, or **public**:

- If it is **private**, its name can be used only by member functions and friends of the class in which it is declared.
- If it is **protected**, its name can be used only by member functions and friends of the class in which it is declared and by member functions and friends of classes derived from this class (see §19.4).
- If it is **public**, its name can be used by any function.

This reflects the view that there are three kinds of functions accessing a class: functions implementing the class (its friends and members), functions implementing a derived class (the derived class's friends and members), and other functions. This can be presented graphically:

![](img/5a770be110e10d07c9c365ae98349a20_614_0.png)

The access control is applied uniformly to names. What a name refers to does not affect the control of its use. This means that we can have **private** member functions, types, constants, etc., as well as **private** data members. For example, an efficient nonintrusive list class often requires data structures to keep track of elements. A list is *nonintrusive* if it does not require modification to its elements (e.g., by requiring element types to have link fields). The information and data structures used to organize the list can be kept **private**:

```cpp
template<class T>
class List {
public:
    void insert(T);
    T get();
    // ...
private:
    struct Link { T val; Link* next; };

    struct Chunk {
        enum { chunk_size = 15 };
        Link v[chunk_size];
        Chunk* next;
    };

    Chunk* allocated;
    Link* free;
    Link* get_free();
    Link* head;
};
```

The definitions of the public functions are pretty straightforward:

```cpp
template<class T>
void List<T>::insert(T val)
{
    Link* lnk = get_free();
    lnk->val = val;
    lnk->next = head;
    head = lnk;
}
```

```cpp
template<class T>
T List<T>::get()
{
    if (head == 0)
        throw Underflow();  // Underflow is my exception class

    Link* p = head;
    head = p->next;
    p->next = free;
    free = p;
    return p->val;
}
```

As is common, the definition of the supporting (here, private) functions are a bit more tricky:

```cpp
template<class T>
typename List<T>::Link* List<T>::get_free()
{
    if (free == 0) {
        // ... allocate a new chunk and place its Links on the free list ...
    }
    Link* p = free;
    free = free->next;
    return p;
}
```

The List<T> scope is entered by saying List<T>:: in a member function definition. However, because the return type of get_free() is mentioned before the name List<T>::get_free() is mentioned, the full name List<T>::Link must be used instead of the abbreviation Link. The alternative is to use the suffix notation for return types (§12.1.4).

```cpp
template<class T>
auto List<T>::get_free() -> Link*
{
    // ...
}
```

Nonmember functions (except friends) do not have such access:

```cpp
template<typename T>
void would_be_meddler(List<T>* p)
{
    List<T>::Link* q = 0;                  // error: List<T>::Link is private
    // ...
    q = p->free;                            // error: List<T>::free is private
    // ...
    if (List<T>::Chunk::chunk_size > 31) {  // error: List<T>::Chunk::chunk_size is private
        // ...
    }
}
```

In a **class**, members are by default *private*; in a **struct**, members are by default *public* (§16.2.4). The obvious alternative to using a member type is to place the type in the surrounding namespace. For example:

```cpp
template<class T>
struct Link2 {
    T val;
    Link2* next;
};

template<class T>
class List {
private:
    Link2<T>* free;
    // ...
};
```

**Link** is implicitly parameterized with **List<T>**'s parameter **T**. For **Link2**, we must make that explicit. If a member type does not depend on all the template class's parameters, the nonmember version can be preferable; see §23.4.6.3.

If the nested class is not generally useful by itself and the enclosing class needs access to its representation, declaring the member class a **friend** (§19.4.2) may be a good idea:

```cpp
template<class T> class List;

template<class T>
class Link3 {
    friend class List<T>;        // only List<T> can access Link3<T>
    T val;
    Link3* next;
};

template<class T>
class List {
private:
    Link3<T>* free;
    // ...
};
```

A compiler may reorder sections of a class with separate access specifiers (§8.2.6). For example:

```cpp
class S {
public:
    int m1;
public:
    int m2;
};
```

The compiler may decide for `m2` to precede `m1` in the layout of an `S` object. Such reordering could come as a surprise to the programmer and is implementation-dependent, so don’t use multiple access specifiers for data members without good reason.

### 20.5.1 protected Members

When designing a class hierarchy, we sometimes provide functions designed to be used by implementers of derived classes but not by the general user. For example, we may provide an (efficient) unchecked access function for derived class implementers and (safe) checked access for others. Declaring the unchecked version **protected** achieves that. For example:

```cpp
class Buffer {
public:
    char& operator[](int i);    // checked access
    // ...
protected:
    char& access(int i);        // unchecked access
    // ...
};

class Circular_buffer : public Buffer {
public:
    void reallocate(char* p, int s);    // change location and size
    // ...
};

void Circular_buffer::reallocate(char* p, int s) // change location and size
{
    // ...
    for (int i=0; i!=old_sz; ++i)
        p[i] = access(i);       // no redundant checking
    // ...
}
```

```cpp
void f(Buffer& b)
{
    b[3] = 'b';        // OK (checked)
    b.access(3) = 'c'; // error: Buffer::access() is protected
}
```

For another example, see `Window_with_border` in §21.3.5.2.

A derived class can access a base class's `protected` members only for objects of its own type:

```cpp
class Buffer {
protected:
    char a[128];
    // ...
};
```

```cpp
class Linked_buffer : public Buffer {
    // ...
};
```

```cpp
class Circular_buffer : public Buffer {
    // ...
    void f(Linked_buffer* p)
    {
        a[0] = 0;       // OK: access to Circular_buffer's own protected member
        p->a[0] = 0;    // error: access to protected member of different type
    }
};
```

This prevents subtle errors that would otherwise occur when one derived class corrupts data belonging to other derived classes.

#### 20.5.1.1 Use of `protected` Members

The simple private/public model of data hiding serves the notion of concrete types (§16.3) well. However, when derived classes are used, there are two kinds of users of a class: derived classes and “the general public.” The members and friends that implement the operations on the class operate on the class objects on behalf of these users. The private/public model allows the programmer to distinguish clearly between the implementers and the general public, but it does not provide a way of catering specifically to derived classes.

Members declared `protected` are far more open to abuse than members declared `private`. In particular, declaring data members `protected` is usually a design error. Placing significant amounts of data in a common class for all derived classes to use leaves that data open to corruption. Worse, `protected` data, like `public` data, cannot easily be restructured because there is no good way of finding every use. Thus, `protected` data becomes a software maintenance problem.

Fortunately, you don't have to use `protected` data; `private` is the default in classes and is usually the better choice. In my experience, there have always been alternatives to placing significant amounts of information in a common base class for derived classes to use directly.
