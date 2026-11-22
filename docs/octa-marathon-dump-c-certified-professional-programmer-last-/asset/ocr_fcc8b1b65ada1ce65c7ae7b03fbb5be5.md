```
bool operator() (int v) {
if (v == val) return true;
return false;
}
};
```

```
int main() {

int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
vector<int> v1(t, t + 10);
if (find(v1.begin(), v1.end(), 6) == find(v1.begin(), v1.end(), F(6))) {
cout<<"Found!\n";
} else {
cout<<"Not found!\n";
}
return 0;
}
```

+   A. it will compile successfully
+   B. it will display Found!
+   C. it will display Not found!
+   D. it will not compile successfully

Answer: D

Explanation: