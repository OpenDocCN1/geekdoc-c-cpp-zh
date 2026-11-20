The Fetch API introduced a `Headers` interface, which can be used to create a Headers object, which can then be added as a property of Request and Response objects.

A new Headers instance is created using a constructor function, as seen in the example below:

```
const headers = new Headers();
```

The constructor function can be provided with an optional argument containing any initial header values:

```
const headers = new Headers({ 'Content-Type': 'text/plain',
=> 'Accept-Charset': 'utf-8', 'Accept-Encoding': 'gzip,deflate'
=> })

```

A Headers object includes the following properties and methods that can be used to access information about the headers, as well as edit the header information.

has() – Can be used to check if the headers object contains the header provided as an argument.

For example:

```
headers.has('Content-Type');
<< true
```

get() - Returns the value of the header provided as an argument

For example:

```
headers.get('Content-Type');
<< 'text/plain'
```