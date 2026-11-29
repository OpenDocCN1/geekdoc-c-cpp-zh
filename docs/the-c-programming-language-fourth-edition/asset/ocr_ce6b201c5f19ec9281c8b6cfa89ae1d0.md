```
{
return os << '{' << p.first << ',' << p.second << '}';
}
```

```
void print_all(const map<string,int>& m, const string& label)
{
cout << label << ":\n{\n";
for_each(m.begin(),m.end(),
[](const pair<string,int>& p) { cout << p << '\n'; }
);
cout << "}\n";
}
```

Here, we don’t need to capture cout or the output operator for pair.

# 11.4.3.3 Lambda and this

How do we access members of a class object from a lambda used in a member function? We can include class members in the set of names potentially captured by adding this to the capture list.

This is used when we want to use a lambda in the implementation of a member function. For example, we might have a class for building up requests and retrieving results: class Request {

```
function<map<string,string>(const map<string,string>&)> oper;
```