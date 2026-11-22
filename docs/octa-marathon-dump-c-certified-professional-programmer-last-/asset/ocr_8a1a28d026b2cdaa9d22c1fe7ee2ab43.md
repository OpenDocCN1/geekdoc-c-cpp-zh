```
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) {out<<setw(3)<<hex<<val; };
int main () {
int t[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
fstream f("test.out", ios::trunc|ios::out);
list<int> l(t, t+10);
for_each(l.begin(), l.end(), Out<int>(f));
f.close(); f.open("test.out");
for( ; f.good(); ) {
int i; f>>i;
cout<<i<<"";
}
f.close();
return 0;
}
```

+   A. file test.out will be opened writing
+   B. file test.out will be truncated
+   C. file test.out will be opened for reading
+   D. no file will be created nor opened
+   E. program will display sequence 1 2 3 4 5 6 7 8 9 10

Answer: A,B,C,E

Explanation:

QUESTION NO: 61