**Matrix<T,N>** has its number of dimensions (its *order*) specified as a template argument (here, *N*). Each dimension has a number of elements (its *extent*) deduced from the initializer list or specified as a *Matrix* constructor argument using the `()` notation. The total number of elements is referred to as its *size()*. For example:

```
```cpp
Matrix<double,1> m1(100); // one dimension: a vector (100 elements)
Matrix<double,2> m2(50,6000); // two dimensions: 50*6000 elements

auto d1 = m1.order(); // 1
auto d2 = m2.order(); // 2

auto e1 = m1.extent(0); // 100
auto e1 = m1.extent(1); // error: m1 is one-dimensional

auto e2 = m2.extent(0); // 50
auto e2 = m2.extent(1); // 6000

auto s1 = m1.size(); // 100
auto s2 = m2.size(); // 50*6000
```
```

We can access *Matrix* elements by several forms of subscripting. For example:

```
```cpp
Matrix<double,2> m {
	[00,01,02,03], // row 0
	[10,11,12,13], // row 1
	[20,21,22,23] // row 2
};

double d1 = m[1,2]; // d==12
double d2 = m[1][2]; // d==12
Matrix<double,1> m1 = m[1]; // row 1: {10,11,12,13}
double d3 = m1[2]; // d==12
```
```

We can define an output function for use in debugging like this:

```
```cpp
template<typename M>
Enable_If<Matrix_type<M>,ostream&>
operator<<(ostream& os, const M& m)
{
	os << "[";
	for (size_t i = 0; i<rows(m); ++i) {
		os << m[i];
		if (i+1<rows(m)) os << ",";
	}
	return os << "]";
}
```
```

Here, *Matrix_type* is a concept (§24.3). *Enable_if* is an alias for *enable_if*’s type (§28.4), so this *operator<<()* returns an *ostream&*.

Given that, `cout<<m` prints: `{[0,1,2,3],[10,11,12,13],[20,21,22,23]}`.