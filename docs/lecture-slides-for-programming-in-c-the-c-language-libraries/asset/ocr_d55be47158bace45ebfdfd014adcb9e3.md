```
1 class Int {
2 public:
3     Int(int x = 0) : value_(x) {}
4     // only allow prefix increment for lvalues
5     Int& operator++() & {++value_; return *this;}
6     // The following allows prefix increment for rvalues:
7     // Int& operator++() {++value_; return *this;}
8     ...
9 private:
10     int value_;
11 };
12
13 int one() {return 1;}
14
15 int main() {
16     int i = 0;
17     int j = ++i; // OK
18     // int k = ++one(); // ERROR (not lvalue)
19     Int x(0);
20     Int y = ++x; // OK
21     // Int z = ++Int(1); // ERROR (not lvalue)
22 }
```