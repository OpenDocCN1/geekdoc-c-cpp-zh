```
};
int main()
{
vector<double> some_vec;
vector<double> vec2;
// ...
double res1;
double res2;
thread t1 {f,some_vec,&res1}; // f(some_vec,&res1) executes in a separate
thread t2 {F{vec2,&res2}};
// F {vec2,&res2}() executes in a separate thread
t1.join();
t2.join();
cout << res1 << ' ' << res2 << '\n';
}
```

I don't consider returning results through arguments particularly elegant, so
I return to this topic in
§5.3.5.1.

# 5.3.4 Sharing Data

Sometimes tasks need to share data. In that case, the access has to be
synchronized so that at most one task at a time has access. Experienced
programmers will recognize this as a simplification (e.g., there is no