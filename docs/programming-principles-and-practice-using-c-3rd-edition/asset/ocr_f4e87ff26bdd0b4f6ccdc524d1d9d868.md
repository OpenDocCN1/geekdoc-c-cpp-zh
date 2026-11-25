really nasty, such as a bad disk read, happens, the input operation lets the stream go bad(), assuming that there is nothing much you can do except to abandon the attempt to get data from that stream. A stream that is bad() is also fail(). This leaves us with this general logic:

```
int i = 0;
cin >> i;
if (cin) // if cin.bad()
    // we get here only if an input operation failed
    if (cin.bad()) // stream corrupted
        error("cin is bad"); // let's get out of here!
if (cin.eof()) {
    // ... this is often when we want a sequence of input operations to end ...
}
if (cin.fail()) { // stream encountered something unexpected
    cin.clear(); // make ready for more input
    // ... somehow recover ...
}
}
```

The !cin can be read as “cin is not good” or “Something went wrong with cin” or “The state of cin is not good()”. It is the opposite of “The operation succeeded.” Note the cin.clear() where we handle fail(). When a stream has failed, we might be able to recover. To try to recover, we explicitly take the stream out of the fail() state, so that we can look at characters from it again; clear() does that – after cin.clear() the state of cin is good().

Here is an example of how we might use the stream state. Consider how to read a sequence of integers that may be terminated by the character * or an “end-of-file” (Ctrl+Z on Windows, Ctrl+D on Linux) into a vector. For example:

+   1 2 3 4 5 *

This could be done using a function like this:

```
void fill_vector(istream& ist, vector<int>& v, char terminator)
// read integers from ist into v until we reach eof() or terminator
{
    for (int x; ist>>x; ) {
        v.push_back(x);
        if (ist.eof()) // fine: we found the end of file
            return;
        if (ist.fail()) // stream corrupted:
            error("ist is bad"); // let's get out of here!
        if (ist.fail()) { // clear up the mess as best we can and report the problem
            ist.clear(); // clear stream state, so that we can look for terminator
            char c = 0;
            ist >> c; // read a character, hopefully terminator
            if (c != terminator) { // unexpected character
                ist.unget(); // put that character back
                ist.clear(ios::failbit); // set the state to fail()
            }
        }
    }
}
```