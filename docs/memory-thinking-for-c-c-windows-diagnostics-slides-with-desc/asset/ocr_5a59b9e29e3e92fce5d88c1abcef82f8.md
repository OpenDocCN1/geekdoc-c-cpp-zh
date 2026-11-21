# Destructor as a Method

```
struct Resource
{
    Resource() { /* acquire */ }
    ~Resource() { /* release */ }
private:
    int m_hData;
};

char buf[sizeof(Resource)];
Resource *pResource = new(buf) Resource();
// ...
pResource->~Resource();
```

Since a destructor is also a method, it is possible to call it directly in cases where we should not use standard delete methods, for example, when objects are allocated using placement new:

```
struct Resource
{
    Resource() { /* acquire */ }
    ~Resource() { /* release */ }
private:
    int m_hData;
};

char buf[sizeof(Resource)];
Resource *pResource = new(buf) Resource();
// ...
pResource->~Resource();
```