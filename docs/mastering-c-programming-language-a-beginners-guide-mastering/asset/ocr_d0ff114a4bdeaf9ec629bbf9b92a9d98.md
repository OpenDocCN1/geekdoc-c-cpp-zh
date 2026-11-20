```
// Check if string start
// with alphabet 'P'
return y[0] == 'P';
}
```

```
vector<string> Parse(vector<string> b,
function<bool(string)>
Parser)
{
    vector<string> ans;
    // Traverse the vector a
    for (auto str : b) {
        if (Parser(str)) {
            ans.push_back(str);
        }
    }
    // Return the resultant vector
    return ans;
}
```

```
// Driver Code
int main()
{
    vector<string> dict = { "hello",
    "hoop",
    "Hi", "for" };
    // Function Call for Higher
    // Functions Call Order
    vector<string> ans = Parse(dict,
    Parser);
```