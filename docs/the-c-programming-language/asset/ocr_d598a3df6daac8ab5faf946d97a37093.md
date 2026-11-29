```
```cpp
void print_all(const map<string,int>& m, const string& label)
{
    cout << label << ":\n";
    for_each(m.begin(),m.end(),
             [](const pair<string,int>& p) { cout << p << '\n'; }
    );
    cout << "\n";
}
```
```

Here, we don’t need to capture cout or the output operator for pair.

# ### 11.4.3.3 Lambda and this

How do we access members of a class object from a lambda used in a member function? We can include class members in the set of names potentially captured by adding this to the capture list. This is used when we want to use a lambda in the implementation of a member function. For example, we might have a class for building up requests and retrieving results:

```
```cpp
class Request {
    function<map<string,string>(const map<string,string>&)> oper;    // operation
    map<string,string> values;                                      // arguments
    map<string,string> results;                                     // targets
public:
    Request(const string& s);                                       // parse and store request

    void execute()
    {
        [this]( ) { results=oper(values); }   // do oper to values yielding results
    }
};
```
```

Members are always captured by reference. That is, [this] implies that members are accessed through this rather than copied into the lambda. Unfortunately, [this] and [=] are incompatible. This implies that incautious use can lead to race conditions in multi-threaded programs (§42.4.6).

# ### 11.4.3.4 mutable Lambdas

Usually, we don’t want to modify the state of the function object (the closure), so by default we can’t. That is, the operator() for the generated function object (§11.4.1) is a const member function. In the unlikely event that we want to modify the state (as opposed to modifying the state of some variable captured by reference; §11.4.3), we can declare the lambda mutable. For example:

```
```cpp
void algo(vector<int>& v)
{
    int count = v.size();
    std::generate(v.begin(),v.end(),
                  [count]()mutable{ return --count; }
    );
}
```
```

The --count decrements the copy of v’s size stored in the closure.