```
```javascript
// Check if the phone number is a mobile number
if (contacts[i].phoneNumbers[j].type == "mobile") {
    // Display the contact name and phone number
    divResults.innerHTML += contacts[i].displayName + ' (' +
    contacts[i].phoneNumbers[j].value + ')';
}
)
}
)
```
```

```
```javascript
// Error callback function for finding contacts
function contactsError(error) {
    // Handle the error appropriately, in this case just display
    alert(error.code);
}
```
```

```
```javascript
// Function to find the contacts
function findAllContacts() {
    // Check if the Contacts API is available
    if (navigator.contacts) {
        // set the array of fields to retrieve
        var arrFields = ['displayName', 'phoneNumbers'];
        // perform the find method on the contacts
        navigator.contacts.find(arrFields, contactsFindSuccess, contactsError);
    } else {
        // let the user know that the Contacts API is not supported
        alert("The Contacts API is not supported in this browser... yet");
    }
}
```
```

```
```
// Initialize the page on load
window.addEventListener('load', init, false);
<script>
<head>
<body>
<h1>Retrieve all contacts with mobile phone numbers</h1>
<button id="findAll">Find All Contacts</button>
<div id="divResults"></div>
</body>
</html>
```
```