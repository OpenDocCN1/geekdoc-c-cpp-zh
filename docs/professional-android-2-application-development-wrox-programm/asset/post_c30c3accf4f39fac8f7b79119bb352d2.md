
icons will never be displayed. You can, however, specify the title and icon to display in the Context Menu's header bar.

Android also supports late runtime population of Context Menus via Intent Filters. This mechanism lets you populate a Context Menu by specifying the kind of data presented by the current View, and asking other Android applications if they support any actions for it.

The most common example of this mechanism is the cut/copy/paste Menu Items available on Edit Text controls. Using Intent Filters to populate Context Menus is covered in detail in the next chapter.

## Handling Context Menu Selections

Context Menu Item selections are handled much the same as Activity Menu selection. You can attach an Intent or Menu Item Click Listener directly to each Menu Item, or use the preferred technique of overriding the onContextItemSelected method on the Activity.

This event handler is triggered whenever a Context Menu Item is selected.

```
@Override
public boolean onContextItemSelected(MenuItem item) {
    super.onContextItemSelected(item);

    [ ... Handle menu item selection ... ]

    return false;
}
```

## Defining Menus in XML

Android lets you define your Menu hierarchies as XML resources.

As with layouts and other resources, this gives you the ability to create different Menus for alternative hardware configurations, languages, or locations. For example, you may wish to move some onscreen options to your menu for small displays.

Menu resources are created as XML files in the res/menu folder of your resources directory. Each menu hierarchy must be created as a separate file, for which the lowercase file name becomes the resource identifier.

Create your Menu hierarchy using the <menu> tag as the root node and a series of <item> tags to specify each Menu Item. Each item node supports attributes to specify the Menu Item properties, including the text, icon, shortcut, and checkbox options.

To create a submenu, simply place a new <menu> tag as a subnode within an <item>.

Listing 4-30 shows how to create the Menu hierarchy described in Listing 4-29 as an XML resource.

```
LISTING 4-30: Defining a menu in XML

<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    android:name="Context Menu">
    <item
        android:id="@+id/item01"
        android:icon="@drawable/menu_item"
        android:title="Item 1">
    </item>
    <item
        android:id="@+id/item02"
        android:checkable="true"
        android:title="Item 2">
    </item>
    <item
        android:id="@+id/item03"
        android:numericShortcut="3"
        android:alphabeticShortcut="3"
        android:title="Item 3">
    </item>
    <item
        android:id="@+id/item04"
        android:title="Submenu">
    <menu
    <item
        android:id="@+id/item05"
        android:title="Submenu Item">
    </item>
    </menu>
    </item>
</menu>
```

To use your Menu resource, use the MenuInflater class within your onCreateOptionsMenu or onCreateContextMenu event handlers, as shown in Listing 4-31.

## Listing 4-31: Inflating an XML menu resource

```
public void onCreateContextMenu(ContextMenu menu, View v,
ContextMenu.ContextMenuInfo menuInfo) {
super.onCreateContextMenu(menu, v, menuInfo);
MenuInflater inflater = getMenuInflater();
inflater.inflate(R.menu.my_menu, menu);
menu.setHeaderTitle("Context Menu");
}
```

## To-Do List Example Continued

In the following example you'll be adding some simple menu functions to the to-do list application you started in Chapter 2 and continued to improve earlier in this chapter.

You will add the ability to remove to-do items using Context and Activity Menus, and improve the use of screen space by displaying the text entry box only when adding a new item.

- 1. Start by importing the packages you need to support Menu functionality into the ToDoList Activity class.

```
import android.view.Menu;
import android.view.MenuItem;
import android.view.ContextMenu;
import android.widget.AdapterView;
```

- 2. Then add private static final variables that define the unique IDs for each Menu Item.

```
static final private int ADD_NEW_TODO = Menu.FIRST;
static final private int REMOVE_TODO = Menu.FIRST + 1;
```

- 3. Now override the onCreateOptionsMenu method to add two new Menu Items, one to add and the other to remove a to-do item. Specify the appropriate text, and assign icon resources and shortcut keys for each item.

```
@Override
public boolean onCreateOptionsMenu(Menu menu) {
 super.onCreateOptionsMenu(menu);

 // Create add new menu item.
 MenuItem itemAdd = menu.add(0, ADD_NEW_TODO, Menu.NONE,
 R.string.add_new);
 MenuItem itemRem = menu.add(0, REMOVE_TODO, Menu.NONE,
 R.string.remove);

 // Assign icons
 itemAdd.setIcon(R.drawable.add_new_item);
 itemRem.setIcon(R.drawable.remove_item);

 // Allocate shortcuts to each of them.
 itemAdd.setShortcut('0', 'a');
 itemRem.setShortcut('1', 'r');

 return true;
}
```

If you run the Activity, pressing the hardware menu button will display the menu as shown in Figure 4-10.

- 4. Having populated the Activity Menu, create a Context Menu. First, modify onCreate to register the List View to use a Context Menu. Then override onCreateContextMenu to populate the Context Menu with a remove item.

```
@Override
public void onCreate(Bundle savedInstanceState) {

 [ ... existing onCreate method ... ]

 registerForContextMenu(myListView);
}

@Override
public void onCreateContextMenu(ContextMenu menu,
 View v,
super.onCreateContextMenu(
        ContextMenu.ContextMenuInfo menuInfo) {
    menu.setHeaderTitle("Selected To Do Item");
    menu.add(0, REMOVE_TODO, Menu.NONE, R.string.remove);
}
```

![](img/5eb9f29342b60beb1c2227e9ed685767_165_0.png)

- 5. Now modify the appearance of the Menu based on the application context. Override the onPrepareOptionsMenu method; the Menu item should be customized to show Cancel rather than Delete if you are currently adding a new to-do item.

```
private boolean addingNew = false;

@Override
public boolean onPrepareOptionsMenu(Menu menu) {
    super.onPrepareOptionsMenu(menu);

    int idx = myListView.getSelectedItemPosition();

    String removeTitle = getString(addingNew ?
            R.string.cancel : R.string.remove);

    MenuItem removeItem = menu.findItem(R.id.REMOVE_TODO);
    removeItem.setTitle(removeTitle);
    removeItem.setVisible(addingNew || idx > -1);

    return true;
}
```

- 6. For the code in Step 5 to work you need to increase the scope of the todoListItems and ListView control beyond the onCreate method. Do the same thing for the ArrayAdapter and EditText to support the add and remove actions when they’re implemented later.

```
private ArrayList<String> todoItems;
private ListView myListView;
private EditText myEditText;
private ArrayAdapter<String> aa;

@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);

    // Get references to UI widgets
    myListView = (ListView)findViewById(R.id.myListView);
    myEditText = (EditText)findViewById(R.id.myEditText);

    todoItems = new ArrayList<String>();
    int resId = R.layout.todoitem_list_item;
    aa = new ArrayAdapter<String>(this, resId, todoItems);
    myListView.setAdapter(aa);

    myEditText.setOnKeyListener(new OnKeyListener() {
        public boolean onKey(View v, int keyCode, KeyEvent event) {
            if (event.getAction() == KeyEvent.ACTION_DOWN)
if (keyCode == KeyEvent.KEYCODE_DPAD_CENTER)
{
    todoItems.add(0, myEditText.getText().toString());
    myEditText.setText("");
    aa.notifyDataSetChanged();
    return true;
}
return false;
});
registerForContextMenu(myListView);
}
```

- 7. Next you need to handle Menu Item clicks. Override the onOptionsItemSelected and onContextItemSelected methods to execute stubs that handle the new Menu Items.

- 7.1. Start by overriding onOptionsItemSelected to handle the Activity Menu selections. For the remove Menu Item you can use the getSelectedItemPosition method on the List View to find the currently highlighted item.

```
@Override
public boolean onOptionsItemSelected(MenuItem item) {
    super.onOptionsItemSelected(item);

    int index = myListView.getSelectedItemPosition();

    switch (item.getItemId()) {
    case (REMOVE_TODO): {
        if (addingNew) {
            cancelAdd();
        } else {
            removeItem(index);
        }
        return true;
    }
    case (ADD_NEW_TODO): {
        addNewItem();
        return true;
    }
    }

    return false;
}
```

- 7.2. Next, override onContextItemSelected to handle Context Menu Item selections. Note that you are using the AdapterView-specific implementation of ContextMenuInfo. This includes a reference to the View that triggered the Context Menu and the index of the data it’s displaying from the underlying Adapter. Use the latter as the index of the item to remove.

```
@Override
public boolean onContextItemSelected(MenuItem item) {
    super.onContextItemSelected(item);
```
