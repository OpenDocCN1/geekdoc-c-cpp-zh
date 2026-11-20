```
mode: 'cors',
redirect: 'follow',
cache: 'no-cache'
});
```

The url property is the first argument, and is required. The second argument is an object made up of any of the other properties listed above.

Once the Request object is assigned to a variable, it can then be used as the parameter of the fetch() method:

```
fetch(request)
.then( // do something with the response )
.catch( // handle any errors)
```

Alternatively, you can enter the URL and object directly as arguments of the fetch() method, without having to create a Request object:

```
fetch('https://example.com/data', {
method: 'GET',
mode: 'cors',
redirect: 'follow',
cache: 'no-cache'
}).then( // do something with the response )
.catch( // handle any errors)
```

# Headers Interface

HTTP headers are used to pass on any additional information about a request or response. Typical information contained in headers includes the file-type of the resource, cookie information, authentication information and when the resource was last modified.