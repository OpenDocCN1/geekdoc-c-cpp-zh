![](bbox=[0.156, 0.066, 0.846, 0.163])

When we leave f(20), we have the same disaster as we had when leaving f() in §18.3 before we added the copy constructor: the elements pointed to by both v and v2 are freed twice (using delete[]). In addition, we have leaked the memory initially allocated for v2’s 4 elements. We “forgot” to free those. The remedy for this copy assignment is fundamentally the same as the copy initialization (§18.3.1). We define an assignment that copies properly:

```
class vector {
    int sz;
    double* elem;
public:
    vector& operator=(const vector& ); // copy assignment
    // ...
};
```

```
vector& vector::operator=(const vector& a)
// make this vector a copy of a
{
    double* p = new double[a.sz]; // allocate new space
    copy(a.elem,a.elem+sz,p); // copy elements
    delete[] elem; // deallocate old space
    elem = p; // now we can reset elem
    sz = a.sz;
    return *this; // return a self-reference (see ...
}
```

Assignment is a bit more complicated than construction because we must deal with the old elements. Our basic strategy is to make a copy of the elements from the source vector:

```
double* p = new double[a.sz]; // allocate new space
copy(a.elem,a.elem.sz,p); // copy elements
```

Then we free the old elements from the target vector:

```
delete[] elem; // deallocate old space
```