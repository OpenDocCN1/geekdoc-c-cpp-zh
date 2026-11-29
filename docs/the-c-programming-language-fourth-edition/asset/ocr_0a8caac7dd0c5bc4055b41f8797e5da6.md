```
// error : attempt to change the value of an initializer-list element return
*x.begin(); // OK
}
```

```
void g()
{
for (int i=0; i!=10; ++i)
cout << f({1,2,3},i) << '\n';
}
```

Had the assignment in f() succeeded, it would have appeared that the value of 1 (in {1,2,3}) could change. That would have done serious damage to some of our most fundamental concepts.

Because initializer_list elements are immutable, we cannot apply a move constructor (§3.3.2, §17.5.2) to them.

A container might implement an initializer-list constructor like this:

```
template<class E>
class Vector {
public:
Vector(std::initializer_list<E> s); // initializer-list constructor
// ...
private:
int sz;
```