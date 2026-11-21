![](bbox=[0.11, 0.1, 0.88, 0.23])

But now say that, through an iterator, we could arbitrarily change the second entry's key, using code that looks something like the following:

+   1. a) What's wrong with the following code? How would you correct it?

```
// Example 8-1: Wrong way to change a
// key in a map<int, string> m.
//
map<int, string>::iterator i = m.find( 13 );
if( i != m.end() )
{
    const_cast<int&>( i->first ) = 9999999; // oops!
}
```

Note that we have to cast away const to get this code to compile. More on that in a moment. The problem here is that the code interferes with the map's internal representation by changing the map's internals in a way that the map isn't expecting and can't deal with.

Example 8-1 corrupts the map's internal structure (see Figure 3). Now, for example, an example traversal will not return the contents of the map in key order, as it should. For example, a search for key 144 will probably fail, even though the key exists in the map. In general, the container is no longer in a consistent or usable state. Note that it is not feasible to require the map to automatically defend itself against such illicit usage, because it can't even detect this kind of change when it occurs. In Example 8-1, the change was made through a reference into the container, without calling any map member functions.

![](bbox=[0.11, 0.74, 0.92, 0.89])