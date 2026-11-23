```
menuItem.setOnMenuItemClickListener(new OnMenuItemClickListener() {
 public boolean onMenuItemClick(MenuItem _menuItem) {
 [ ... execute click handling, return true if handled ... ]
 return true;
 }
 });
```

Intents An Intent assigned to a Menu Item is triggered when the clicking of a Menu Item isn't handled by either a MenuItemClickListener or the Activity's onOptionsItemSelected handler. When the Intent is triggered Android will execute startActivity, passing in the specified Intent.

```
menuItem.setIntent(new Intent(this, MyOtherActivity.class));
```

# # Dynamically Updating Menu Items

By overriding your Activity's onPrepareOptionsMenu method you can modify a Menu based on an application's current state immediately before the Menu is displayed. This lets you dynamically disable/enable Menu Items, set visibility, and modify text.

To modify Menu Items dynamically you can either find a reference to them in the onCreateOptionsMenu method when they're created, or you can use the findItem method on the Menu object, as shown in Listing 4-27, where onPrepareOptionsMenu is overridden.

```
LISTING 4-27: Dynamic menu modification

@Override
public boolean onPrepareOptionsMenu(Menu menu) {
 super.onPrepareOptionsMenu(menu);

 MenuItem menuItem = menu.findItem(MENU_ITEM);

 [ ... modify menu items ... ]

 return true;
}
```

# # Handling Menu Selections

Android handles all of an Activity's Menu Item selections using a single event handler, the onOptionsItemSelected method. The Menu Item selected is passed in to this method as the MenuItem parameter.

To react to the menu selection, compare the item.getItemId value to the Menu Item identifiers you used when populating the Menu, and react accordingly, as shown in Listing 4-28.

```
LISTING 4-28: Handling Menu Item selections

public boolean onOptionsItemSelected(MenuItem item) {
 super.onOptionsItemSelected(item);
```