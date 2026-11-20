# Putting It All Together

We can use the Headers, Request and Response objects to put together a typical example that sets up the URL, Request and Headers before calling the fetch() method:

```
const url = 'https://example.com/data';
const headers = new Headers({ 'Content-Type': 'text/plain',
  'Accept-Charset' : 'utf-8', 'Accept-Encoding': 'gzip,deflate'
})

const request = (url,{
  headers: headers
})

fetch(request)
.then(function(response) {
  if(response.ok) {
    return response;
  }
  throw Error(response.statusText);
})
.then( response => // do something with response )
.catch( error => console.log('There was an error!' ) )
```

# Receiving Information

To demonstrate how to update a web page using Ajax, we'll need to set up a demonstration page. Create a file called ajax.html that contains the following code:

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Ajax Example</title>
```