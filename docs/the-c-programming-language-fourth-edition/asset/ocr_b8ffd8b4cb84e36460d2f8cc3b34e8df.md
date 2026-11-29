As shown, default in-class initializers provide an opportunity for documentation of common cases.

An in-class member initializer can use names that are in scope at the point of their use in the member declaration. Consider the following headache-inducing technical example: **int count = 0;**

```
```cpp
int countt2 = 0;

int f(int i) { return i+count; }

struct S {
int m1 {count2};

// that is ,::count2

int m2 {f(m1)};

// that is, this->m1+::count; that is, ::count2+::count

ptg10564057

S() { ++count2; }

// very odd constructor
};

int main()
{
S s1; // {0,0}

++count;

S s2; // {1,2}
```
```