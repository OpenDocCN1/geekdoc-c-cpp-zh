```
//start at "007", go to "ace"
var boundRange = IDBKeyRange.bound("007", "ace");
//start at item after "007", go to "ace"
var boundRange = IDBKeyRange.bound("007", "ace", true);
//start at item after "007", go to item before "ace"
var boundRange = IDBKeyRange.bound("007", "ace", true, true);
//start at "007", go to item before "ace"
var boundRange = IDBKeyRange.bound("007", "ace", false, true);
```

Once you have defined a range, pass it into the openCursor() method and you'll create a cursor that stays within the constraints:

```
var store = db.transaction("users").objectStore("users"),
    range = IDBKeyRange.bound("007", "ace");
request = store.openCursor(range);

request.onsuccess = function(event) {
    var cursor = event.target.result;
    if (cursor) { //always check
        console.log("Key: " + cursor.key + ", Value: " +
            JSON.stringify(cursor.value));
        cursor.continue(); //go to the next one
    } else {
        console.log("Done!");
    }
};
```

This example outputs only the values between keys "007" and "ace", which are fewer than the previous section's example.

# Setting Cursor Direction

There are actually two arguments to openCursor(). The first is an instance of IDBKeyRange and the second is a numeric value indicating the direction. These constants are specified as constants on IDBCursor as discussed in the querying section. Firefox 4+ and Chrome once again have different implementations, so the first step is to normalize the differences locally:

```
var IDBCursor = window.IDBCursor || window.webkitIDBCursor;
```

Normally cursors start at the first item in the object store and progress toward the last with each call to continue() or advance(). These cursors have the default direction value of IDBCursor.NEXT. If there are duplicates in the object store, you may want to have a cursor that skips over the duplicates. You can do so by passing IDBCursor.NEXT_NO_DUPLICATE into openCursor() as the second argument:

```
var store = db.transaction("users").objectStore("users"),
    request = store.openCursor(null, IDBCursor.NEXT_NO_DUPLICATE);
```