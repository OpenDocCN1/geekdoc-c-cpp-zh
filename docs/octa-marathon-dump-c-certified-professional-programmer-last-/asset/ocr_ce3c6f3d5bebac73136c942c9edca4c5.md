```
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<“ ”; } };
int main() {
B t1[]={1,2,3,4,5,6,7,8,9,10};
B t2[]={1,2,3,4,5,6,7,8,9,10};
vector<B> v1(t1, t1+10);
vector<B> v2(t2, t2+10);
vector<B> v3(10);
transform(v1.begin(), v1.end(), v2.rbegin(), v3.begin(), minus<B>());
for_each(v3.rbegin(), v3.rend(), Out<B>(cout));cout<<endl;
return 0;
}
```

Program outputs:

+   - A. 9 7 5 3 1 ?1 ?3 ?5 ?7 ?9
+   - B. ?1 ?3 ?5 ?7 ?9 9 7 5 3 1
+   - C. 1 3 5 7 9 ?1 ?3 ?5 ?7 ?9
+   - D. 1 3 5 7 9 ?1 ?3 ?5 ?7 ?9
+   - E. ?9 ?7 ?5 ?3 ?1 3 5 7 9
+   - Answer: A
+   - Explanation:

# QUESTION NO: 151

What happens when you attempt to compile and run the following code?

```
#include <iostream>
```