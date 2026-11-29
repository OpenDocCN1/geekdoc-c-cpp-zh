```
complex operator*(complex a, complex b) { return a*=b; }
```

```
complex operator/(complex a, complex b) { return a/=b; }
```

Here, I use the fact that an argument passed by value is copied, so that I can modify an argument without affecting the caller's copy, and use the result as the return value.

The definitions of == and != are straightforward:

```
bool operator==(complex a, complex b)
// equal
{
return a.real()==b.real() && a.imag()==b.imag();
}
```

```
bool operator!=(complex a, complex b)
// not equal
{
return !(a==b);
}
```

```
complex sqr t(complex);
// ...
```

Class complex can be used like this:

```
void f(complex z)
{
```