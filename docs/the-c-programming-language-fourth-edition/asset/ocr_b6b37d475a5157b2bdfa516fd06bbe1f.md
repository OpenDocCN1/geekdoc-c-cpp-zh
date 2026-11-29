```
};
inline MVmul operator*(const Mat2d& mm, const Vec& vv)
{
    return MVmul(mm,vv);
}
```

This “multiplication” should replace the one from §29.3 and does nothing except store references to its operands; the evaluation of M*V is deferred. The object produced by * is closely related to what is called a closure in many technical communities. Similarly, we can deal with what happens if we add a Vec:

```
struct MVmulVadd {
    const Mat2d& m;
    const Vec& v;
    const Vec& v2;
}
ptg10564057
MVmulVadd(const MVmul& mv, const Vec& vv) :m(mv.m), v(mv.v),
v2(vv) {}
operator Vec(); // evaluate and return result
};
inline MVmulVadd operator+(const MVmul& mv, const Vec& vv)
{
    return MVmulVadd(mv,vv);
```