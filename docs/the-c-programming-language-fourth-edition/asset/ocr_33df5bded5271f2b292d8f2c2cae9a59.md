```
// assume that v is sorted on its "name" field
{
auto er = equal_range(v.begin(),v.end(),Record{"Reg"},rec_eq);
```

# Section 5.4.3

# pair and tuple

127

```
for (auto p = er.first; p!=er.second; ++p)
// print all equal records
cout << *p; // assume that << is defined for Record
}
```

The first member of a **pair** is called **first** and the second member is called **second**. This naming is not particularly creative and may look a bit odd at first, but such consistent naming is a boon when we want to write generic code.

The standard-library **pair** (from <utility>) is quite frequently used in the standard library and elsewhere. A **pair** provides operators, such as =, ==, and < , if its elements do. The **make_pair()** function makes it easy to create a **pair** without explicitly mentioning its type (§34.2.4.1). For example: **void f(vector<string>& v)**

```
{
auto pp = make_pair(v.begin(),2); // pp is a pair<vector<string>::iterator,int>
// ...
}
```