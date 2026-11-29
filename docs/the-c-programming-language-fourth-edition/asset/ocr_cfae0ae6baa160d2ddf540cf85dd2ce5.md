others. A copy constructor is supposed to make a copy of an object without modifying it. Similarly, you can use const X& as the return type of the copy assignment. My opinion is that doing so causes more confusion than it is worth, so my discussion of copy assumes that the two operations have the conventional types.

Consider a simple two-dimensional Matrix:

```
ptg10564057
template<class T>
class Matrix {
array<int,2> dim;
// two dimensions
T* elem; // pointer to dim[0]*dim[1] elements of type T
public:
Matrix(int d1, int d2) :dim{d1,d2}, elem{new T[d1*d2]} { }
// simplified (no error handling)
int size() const { return dim[0]*dim[1]; }
Matrix(const Matrix&);
// copy constr uctor
Matrix& operator=(const Matrix&); // copy assignment
Matrix(Matrix&&); // move constr uctor
Matrix& operator=(Matrix&&);
// move assignment
```