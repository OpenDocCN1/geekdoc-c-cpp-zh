Given these definitions, we can define Vectors like this:

```
Vector<char> vc(200);
// vector of 200 characters
Vector<string> vs(17);
// vector of 17 strings
Vector<list<int>> vli(45);
// vector of 45 lists of integers
```

The >> in Vector<list<int>> terminates the nested template arguments; it is not a misplaced input operator. It is not (as in C++98) necessary to place a space between the two > s.

We can use Vectors like this:

```
void write(const Vector<string>& vs)
// Vector of some strings
{
for (int i = 0; i!=vs.size(); ++i)
cout << vs[i] << '\n';
}
```

To support the range-for loop for our Vector, we must define suitable begin() and end() functions: template<typename T>

```
T* begin(Vector<T>& x)
```