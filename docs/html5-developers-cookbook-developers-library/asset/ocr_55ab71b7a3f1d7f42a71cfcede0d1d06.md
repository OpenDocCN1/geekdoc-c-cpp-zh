```
// set our info in the div
myShoppingList.innerHTML = tableRow;
)

// add a grocery item to our database groceryitems table
function addGroceryItem() {
    // open our database transaction async call
    shoppingdb.transaction(function(tx) {
        // retrieve our data for the grocery item
        var itemname = document.getElementById('item').value;
        var quantity = parseInt(document.getElementById('quantity').value);
        var deptid = parseInt(document.getElementById('deptid').value);
        // perform our executeSql insert
        tx.executeSql('INSERT INTO groceryitems(quantity, itemname, deptid) VALUES
            (?,?,?)',
            [quantity, itemname, deptid], getGroceryItems, onDbError);
    });
})

// function remove an item from the list
function deleteItem(id) {
    // start our transaction
    shoppingdb.transaction(function(tx) {
        // execute sql to delete the item from the database
        tx.executeSql('DELETE FROM groceryitems WHERE itemid=?',
            [id], getGroceryItems, onDbError);
    });
}

// function reset grocery list
function resetGroceryList() {
    // start our transaction
    shoppingdb.transaction(function(tx) {
        // execute our sql to drop the grocery item table
        tx.executeSql('DROP TABLE groceryitems', [], nullHandler, onDbError);
    });
}

// function remove DATABASE
function removeDatabase() {
    // start our transaction
    shoppingdb.transaction(function(tx) {
        // drop our tables
        tx.executeSql('DROP TABLE departments', [], nullHandler, onDbError);
    });
}
```