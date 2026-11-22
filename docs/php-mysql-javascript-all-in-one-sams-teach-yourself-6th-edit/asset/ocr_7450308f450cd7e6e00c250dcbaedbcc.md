The library in Listing 11.1 will be used in the two examples later in this chapter. This listing shows the complete AJAX library, in a bit of a verbose fashion so that you can see all the inner-workings as you go.

# LISTING 11.1 The AJAX Library

```
// global variables to keep track of the request
// and the function to call when done
var ajaxreq=false, ajaxCallback;

// ajaxRequest: Sets up a request
function ajaxRequest(filename) {
  try {
    //make a new request object
    ajaxreq = new XMLHttpRequest();
  } catch (error) {
    return false;
  }
}
ajaxreq.open("GET", filename);
ajaxreq.onreadystatechange = ajaxResponse;
ajaxreq.send(null);
}

// ajaxResponse: Waits for response and calls a function
function ajaxResponse() {
  if (ajaxreq.readyState == 4) return;
  if (ajaxreq.status==200) {
    // if the request succeeded...
    if (ajaxCallback) ajaxCallback();
  } else alert("Request failed: " + ajaxreq.statusText);
  return true;
}
```

The following sections explain the library’s code in a bit more detail.

# The ajaxRequest Function

The ajaxRequest function handles all the steps necessary to create and send an XMLHttpRequest object. First, it creates the XMLHttpRequest object. We use try and catch when creating the request just to ensure that we do not continue moving forward if an error occurs.

# The ajaxResponse Function

The ajaxResponse function is used as the onreadystatechange event handler. This function first checks the readyState property for a value of 4. If it has a different value, the function returns without doing anything. The full range of values are: