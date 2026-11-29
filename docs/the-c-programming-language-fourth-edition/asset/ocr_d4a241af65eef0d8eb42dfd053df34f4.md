```
void k(complex z)
{
int i = pow(2,2);
// invoke pow(int,int)
double d = pow(2.0,2.0);
// invoke pow(double,double)
complex z2 = pow(2,z); // invoke pow(double,complex)
complex z3 = pow(z,2); // invoke pow(complex,int)
complex z4 = pow(z,z); // invoke pow(complex,complex)
}
```

# 330 Functions

# Chapter

# 12

In the process of choosing among overloaded functions with two or more arguments, a best match is found for each argument using the rules from §12.3. A function that is the best match for one argument and a better or equal match for all other arguments is called. If no such function exists, the call is rejected as ambiguous. For example:

```
void g()
{
double d = pow(2.0,2);
// error : pow(int(2.0),2) or pow(2.0,double(2))?
```