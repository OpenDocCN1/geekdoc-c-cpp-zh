```
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<"" ; } };
template<typename A>
struct Add : public binary_function<A, A, A> {
A operator() (const A &a, const A & b) const { return a+b; } };
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
deque<B> d1(t, t+10);
deque<B> d2(10);
```

```
transform(d1.begin(), d1.end(), d2.begin(), bind2nd(Add<B>(), 1));
for_each(d2.rbegin(), d2.rend(), Out<B>(cout));cout<<endl;
return 0;
}
```

Program outputs:

+   A. 1 2 3 4 5 6 7 8 9 10
+   B. 2 3 4 5 6 7 8 9 10 11
+   C. 10 9 8 7 6 5 4 3 2 1
+   D. 11 10 9 8 7 6 5 4 3 2