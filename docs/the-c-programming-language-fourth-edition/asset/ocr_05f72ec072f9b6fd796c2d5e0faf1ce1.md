```
auto y = stoll(&ss[dist]);
```

```
// x = 4567801234 (a long long)
```

This is not my favorite interface for parsing several numbers from a string. I prefer to use a string_stream (§38.2.2).

Initial whitespace is skipped. For example:

```
string s = "
123.45";
auto x1 = stoi(s);
// x1 = 123
```

The base argument can be in the range [2:36] with the 0123456789abcdefghijklmnopqrstuvwxyz used as “digits” with their value determined by their position in this sequence. Any further base value will be an error or an extension. For example:

ptg10564057

```
string s4 = "149F";
auto x5 = stoi(s4);
// x5 = 149
auto x6 = stoi(s4,nullptr,10);
// x6 = 149
auto x7 = stoi(s4,nullptr,8);
// x7 = 014
auto x8 = stoi(s4,nullptr,16);
```