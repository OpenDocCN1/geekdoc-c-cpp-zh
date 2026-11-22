```
using namespace std;

void myfunction(int i) {
cout << " " << i;
}
```

```
int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
set<int> s1(t, t+10);
vector<int> v1(s1.rbegin(), s1.rend());
swap(s1, v1);
for_each(v1.begin(), v1.end(), myfunction);
for_each(s1.begin(), s1.end(), myfunction);
return 0;
}
```

Program outputs:

+   A. 10 9 8 7 6 5 4 3 2 1 1 2 3 4 5 6 7 8 9 10
+   B. compilation error
+   C. 1 2 3 4 5 6 7 8 9 10 1 2 3 4 5 6 7 8 9 10
+   D. 10 9 8 7 6 5 4 3 2 1 10 9 8 7 6 5 4 3 2 1
+   Answer: B