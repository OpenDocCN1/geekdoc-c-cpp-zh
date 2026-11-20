```
fetch(url)
.then( response => response.blob() ); // transforms the
↵ data into a blob object
.then( blob => console.log(blob.type) )
.catch( error => console.log('There was an error: ',
↵ error))
```

This example is similar to the text example above, but we use the blob() method to return a blob object. We then use the type property to log the MIME-type to log what type of file we have received.

# JSON Responses

JSON is probably the most common format for AJAX responses. The json() method is used to deal with these by transforming a stream of JSON data into a promise that resolves to a JavaScript object.

Here is an example of how a JSON response promise would be resolved:

```
fetch(url)
.then( response => response.json() ); // transforms the
↵ JSON data into a JavaScript object
.then( data => console.log(Object.entries(data)) )
.catch( error => console.log('There was an error: ',
↵ error))
```

Again, this is very similar to the earlier examples, except this response returns some JSON data that is then resolved as a JavaScript object. This means we can manipulate the object using JavaScript. In the example below, the Object.entries() method is used to view the key and value pairs in the returned object.