
## Menu Item Options

Android supports most of the traditional Menu Item options you're probably familiar with, including icons, shortcuts, checkboxes, and radio buttons, as listed here:

- **Checkboxes and radio buttons** Checkboxes and radio buttons on Menu Items are visible in expanded menus and submenus, as shown in Figure 4-9. To set a Menu Item as a checkbox, use the setCheckable method. The state of that checkbox is controlled via setChecked. A radio button group is a group of items displaying circular buttons, in which only one item can be selected at any given time. Checking one of these items will automatically uncheck any checked item in the same group. To create a radio button group, assign the same group identifier to each item and then call Menu.setGroupCheckable, passing in that group identifier and setting the exclusive parameter to true. Checkboxes are not visible in the icon menu, so Menu Items that feature checkboxes should be reserved for submenus and items that appear only in the expanded menu. The following code snippet shows how to add a checkbox and a group of three radio buttons.

```
// Create a new check box item.
menu.add(0, CHECKBOX_ITEM, Menu.NONE, "CheckBox").setCheckable(true);

// Create a radio button group.
menu.add(RB_GROUP, RADIOBUTTON_1, Menu.NONE, "Radiobutton 1");
menu.add(RB_GROUP, RADIOBUTTON_2, Menu.NONE, "Radiobutton 2");
menu.add(RB_GROUP, RADIOBUTTON_3, Menu.NONE, "Radiobutton 3");

// "Radiobutton 3" setChecked(true);
menu.setGroupCheckable(RB_GROUP, true, true);
```

- **Shortcut keys** You can specify a keyboard shortcut for a Menu Item using the setShortcut method. Each call to setShortcut requires two shortcut keys, one for use with the numeric keypad and a second to support a full keyboard. Neither key is case-sensitive.

```
// Add a shortcut to this menu item, '0' if using the numeric keypad
// or 'b' if using the full keyboard.
menuItem.setShortcut('0', 'b');
```

- **Condensed titles** The icon menu does not display shortcuts or checkboxes, so it's often necessary to modify its display text to indicate its state. The setTitleCondensed method lets you specify text to be displayed only in the icon menu.

```
menuItem.setTitleCondensed("Short Title");
```

- **Icons** The icon property is a Drawable resource identifier for an icon to be used in the Menu Items. Icons are displayed only in the icon menu; they are not visible in the extended menu or submenus. You can specify any Drawable resource as a menu icon, though by convention menu icons are generally grayscale and use an embossed style.

```
menuItem.setIcon(R.drawable.menu_item_icon);
```

- **Menu item click listener** An event handler that will execute when the Menu Item is selected. For efficiency, the use of such an event handler is discouraged; instead, Menu Item selections should be handled by the onOptionsItemSelected handler, as shown later in this section.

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

## Dynamically Updating Menu Items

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

## Handling Menu Selections

Android handles all of an Activity's Menu Item selections using a single event handler, the onOptionsItemSelected method. The Menu Item selected is passed in to this method as the MenuItem parameter.

To react to the menu selection, compare the item.getItemId value to the Menu Item identifiers you used when populating the Menu, and react accordingly, as shown in Listing 4-28.

```
LISTING 4-28: Handling Menu Item selections

public boolean onOptionsItemSelected(MenuItem item) {
 super.onOptionsItemSelected(item);

// Find which menu item has been selected
switch (item.getItemId()) {
  // Check for each known item
  case (MENU_ITEM):
    [ ... Perform menu handler actions ... ]
    return true;
  }

  // Return false if you have not handled the menu item.
  return false;
}
```

## Submenus and Context Menus

Context menus use the same floating window as the submenu shown in Figure 4-9. While their appearance is the same, the two menu types are populated differently.

### Creating Submenus

Submenus are displayed as regular Menu Items that, when selected, reveal more items. Traditionally, submenus are displayed in a hierarchical tree layout. Android uses a different approach to simplify menu navigation for small-screen devices. Rather than a tree structure, selecting a submenu presents a single floating window that displays all of its Menu Items.

You can add submenus using the addSubMenu method. It supports the same parameters as the add method used to add normal Menu Items, enabling you to specify a group, unique identifier, and text string for each submenu. You can also use the setHeaderIcon and setIcon methods to specify an icon to display in the submenu's header bar or icon menu, respectively.

The Menu Items within a submenu support the same options as those assigned to the icon or extended menus. However, unlike traditional systems, Android does not support nested submenus.

The following code snippet shows an extract from an implementation of the onCreateMenuOptions code that adds a submenu to the main menu, sets the header icon, and then adds a submenu Menu Item:

```
SubMenu sub = menu.addSubMenu(0, 0, Menu.NONE, "Submenu");
sub.setHeaderIcon(R.drawable.icon);
sub.setIcon(R.drawable.icon);

MenuItem submenuItem = sub.add(0, 0, Menu.NONE, "Submenu Item");
```

### Using Context Menus

Context Menus are contextualized by the currently focused View and are triggered by the user's pressing the trackball, middle D-pad button, or a View for around three seconds.

You define and populate Context Menus much as you define and populate Activity Menus. There are two options available for creating Context Menus for a particular View.

### Creating Context Menus

One option is to create a generic ContextMenu object for a View class by overriding a View's onCreateContextMenu handler, as shown here:

```
@Override
public void onCreateContextMenu(ContextMenu menu) {
    super.onCreateContextMenu(menu);
    menu.add("ContextMenuItem1");
}
```

The Context Menu created here will be available within any Activity that includes this View class.

The more common alternative is to create Activity-specific Context Menus by overriding the Activity's onCreateContextMenu method, and registering the Views that should use it using the registerForContextMenu as shown in Listing 4-29.

![](img/5eb9f29342b60beb1c2227e9ed685767_162_0.png)

### LISTING 4-29: Assigning a Context Menu to a View

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    EditText view = new EditText(this);
    setContentView(view);

    registerForContextMenu(view);
}
```

Once a View has been registered, the onCreateContextMenu handler will be triggered the first time a Context Menu should be displayed for that View.

Override onCreateContextMenu and check which View has triggered the menu creation in order to populate the Context Menu parameter with the appropriate Menu Items, as shown in this extension to Listing 4-29.

```
@Override
public void onCreateContextMenu(ContextMenu menu, View v,
        ContextMenu.ContextMenuInfo menuInfo) {
    super.onCreateContextMenu(menu, v, menuInfo);

    menu.setHeaderTitle("Context Menu");
    menu.add(0, menu.FIRST, Menu.NONE, "menu_item");
    /* Item 1 */ setIcon(R.drawable.menu_item);
    menu.add(0, menu.FIRST+1, Menu.NONE, "Item 2").setCheckable(true);
    menu.add(0, menu.FIRST+2, Menu.NONE, "Item 3").setShortcut('3', '3');
    SubMenu sub = menu.addSubMenu("Submenu");
    sub.add("Submenu Item");
}
```

As shown in the preceding code, the ContextMenu class supports the same add method as the Menu class, so you can populate a Context Menu in the same way that you populate Activity menus — using the add method. This includes using the add method to add submenus to your Context Menus. Note that
