In each case, the exact effect of opening a file may depend on the operating system, and if an operating system cannot honor a request to open a file in a certain way, the result will be a stream that is not in the good() state.

An example:

```
void my_code(ostream& os); // my code can use any ostream
ostrstream os; // o for "output"
ofstream of("my_file");
if (!of) error("couldn't open 'my_file' for writing");
my_code(os); // use a string
my_code(of); // use a file
```

See §11.3.

# B.7.2 Error handling

An iostream can be in one of four states:

| Stream states |
|---|
| good() The operations succeeded. |
| eof() We hit end of input ("end of file"). |
| fail() Something unexpected happened (e.g., we looked for a digit and found 'x'). |
| bad() Something unexpected and serious happened (e.g., a disk read error). |

By using s.exceptions(), a programmer can request an iostream to throw an exception if it turns from good() into another state (see §10.6).

Any operation attempted on a stream that is not in the good() state has no effect; it is a “no op”.

An iostream can be used as a condition. In that case, the condition is true (succeeds) if the state of the iostream is good(). That is the basis for the common idiom for reading a stream of values:

```
for (X buf; cin>>buf; ) { // buf is an “input buffer” for holding one value of type X
// ... do something with buf ...
}
// we get here when >> couldn't read another X from cin
```