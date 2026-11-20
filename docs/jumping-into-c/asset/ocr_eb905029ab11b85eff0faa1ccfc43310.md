One thing to be aware of is that you can declare a variable to be const inside of a loop, even if you reset the variable each time through the loop:

```
```cpp
for ( int i = 0; i < 10; i++ )
{
    const int i_squared = i * i;
    cout << i_squared;
}
```
```

The variable i_squared can be declared const even though it is being set each time through the loop. The reason is that the variable i_squared has a scope that is entirely within the loop body. Each time through the loop, the i_squared variable is, from the compiler's perspective, recreated.

# ## Const and the STL

In the last chapter on the STL, we looked at a function that could display a map. You might have noticed that the map is being passed by value, which means the whole map needs to be copied to get passed into the displayMap function. Here's that function again:

```
```cpp
void displayMap (map<string, string> map_to_print) // map is copied!
{
    for ( map<string, string>::iterator itr = map_to_print.begin(), end =
            map_to_print.end();
            itr != end;
            ++itr )
    {
        cout << itr->first << " --> " << itr->second << endl;
    }
}
```
```

It would be great to use references here to avoid copying the map by making it a reference, and it would be even better to make it a const reference, to make it clear that this is purely a display function, not something that edits the map in any way.

```
```cpp
void displayMap (const map<string, string>& map_to_print)
{
    for ( map<string, string>::iterator itr = map_to_print.begin(), end =
            map_to_print.end();
            itr != end;
            ++itr )
    {
        cout << itr->first << " --> " << itr->second << endl;
    }
}
```
```

If you do this, you'll run into a wall of compiler errors! The problem is that by making the map const, you're saying that no-one should be able to modify elements in the map, but iterators allow modifications to the map. For example, you could write:

```
```cpp
if ( itr->first == "Alex Allain" )
{
    itr->second = "webmaster2@cprogramming.com"
}
```
```