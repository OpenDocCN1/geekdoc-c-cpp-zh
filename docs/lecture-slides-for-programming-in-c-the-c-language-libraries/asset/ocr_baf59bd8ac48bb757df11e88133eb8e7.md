+   be careful about initialization order of global objects

+   Example (program with three source files):

```
1 int main() {
2 }

1 #include <vector>
2 std::vector<int> v = {1, 2, 3, 4};

1 #include <vector>
2 extern std::vector<int> v;
3 std::vector<int> w = {v[0], v[1]};
```

+   no guarantee that v will be constructed before w

+   bad things will happen if w is constructed before v

+   no guarantee about order of initialization between translation units (i.e., source files [loosely speaking])