A reference to an array of T, where the values of the list can be implicitly converted to T

Technically, case [2] covers all examples, but I find it easier to think of the three cases separately.

Consider:

# 320 Functions

# Chapter

12

```
template<class T>
void f1(initializer_list<T>);
struct S {
int a;
string s;
};
void f2(S);
template<class T, int N>
void f3(T (&r)[N]);
void f4(int);
void g()
{
f1({1,2,3,4}); // T is int and the initializer_list has size() 4
```