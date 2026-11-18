```
// update our visits variable
sessionStorage.setItem('visits', visits);

// display the number of session visits
divVisits.innerHTML = 'Session page visits: ' + visits;
} else (
// sessionStorage not available
divVisits = 'Window sessionStorage is not available';
)

// onload launch our init function
window.addEventListener('load', init, false);
```

```
<script>
</head>
<body>
<div id="divVisits"></div>
</body>
</html>
```

When you load the page created in Listing 11.1 in your browser, the init function will be launched. The init function will first check to see whether the sessionStorage object is available in the window by checking for window.sessionStorage. If the sessionStorage object is not available, then you will display a message in your div on the page.

Assuming that the session Storage object is available, the JavaScript code then checks to see whether the key "visits" exists by asking for the value through the dot notation: sessionStorage.visits. If the key "visits" exists, then the value will be returned, and the check will pass. Otherwise, you know that this is the first time for this session and will start the "visits" count at 1. If the key is in session storage, then to demonstrate the get method of retrieving values, you will retrieve the value of the key via the getItem method. When the value is retrieved, you will convert the "visits" string value to an integer data type with parseInt. This conversion must be done because all values in web storage are stored as basic strings. If your script is storing and then retrieving other data types, you will want to convert these strings to their proper types.

After you have either retrieved the number of visits and incremented it by 1 or set the initial value to 1, the script will then update the "visits" key in the session storage with the setItem method. If the key was not in session storage previously, then setItem will add the key/value pair, but if the "visits" key was already in session storage, then the value will be updated with the new number of visits.