```
vector<char> v;
// v=={} because of vector's default constructor
string* ps {new string};
// *ps is "" because of string's default constructor
// ...
}
```

162

# Types and Declarations

# Chapter 6

If you want initialization of local variables of built-in type or objects of built-in type created with new, use {}. For example:

```
void ff()
{
int x {};
// x becomes 0
char buf[1024]{};
// buf[i] becomes 0 for all i
int* p {new int{10}}; // *p becomes 10
char* q {new char[1024]{}}; // q[i] becomes 0 for all i
// ...
```