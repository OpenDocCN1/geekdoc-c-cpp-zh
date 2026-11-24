fine a specific specialization. This is usually done when a general template is unsuitable for a particular set of arguments. For example:

```
template<class T> struct Compare {
    // general compare
    bool operator()(const T& a, const T& b) const
    {
        return a<b;
    }
};
```

```
template<> struct Compare<const char*> {
    // compare C-style strings
    bool operator()(const char* a, const char* b) const
    {
        return strcmp(a,b)==0;
    }
};
```

```
Compare<int> c2; // general compare
Compare<const char*> c; // C-style string compare

bool b1 = c2(1,2); // use general compare
bool b2 = c("asd", "dfg"); // use C-style string compare
```

For functions, the rough equivalent is achieved through overloading:

```
template<class T> bool compare(const T& a, const T& b)
{
    return a<b;
}
```

```
bool compare (const char* a, const char* b) // compare C-style strings
{
    return strcmp(a,b)==0;
}
```

```
bool b3 = compare(2,3); // use general compare
bool b4 = compare("asd", "dfg"); // use C-style string compare
```

Separate compilation of templates (i.e., keeping declarations only in header files and unique definitions in .cpp files) does not work portably, so if a template needs to be used in several .cpp files, put its complete definition in a header file.