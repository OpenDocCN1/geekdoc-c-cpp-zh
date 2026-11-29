```
}
```

Similarly, the potential ambiguities do not occur for lists of elements of nonintegral types: vector<string> v1 { "Anya" };

```
// OK: v1 has one element (with the value "Anya")
vector<string> v2 = {"Courtney"}; // OK: v2 has one element (with the value "Courtney") void f(const vector<string>&);
void g()
{
v1 = {"Gavin"};
// OK: v1 now has one element (with the value "Gavin")
f({"Norah"}); // OK: f is called with the list {"Norah"}
}
```

# 17.4 Member and Base Initialization

Constructors can establish invariants and acquire resources. Generally, they do that by initializing class members and base classes.

# 17.4.1 Member Initialization

Consider a class that might be used to hold information for a small organization: class Club {

```
string name;
vector<string> members;
vector<string> officers;
```