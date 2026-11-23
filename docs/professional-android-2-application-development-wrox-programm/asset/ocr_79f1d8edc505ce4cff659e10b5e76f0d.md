# LISTING 4-8 (continued)

```
String infservice = Context.LAYOUT_INFLATER_SERVICE;
LayoutInflater li;
li = (LayoutInflater)getContext().getSystemService(infservice);
li.inflate(R.layout.clearable_edit_text, this, true);

// Get references to the child controls.
editText = (EditText)findViewById(R.id.editText);
clearButton = (Button)findViewById(R.id.clearButton);

// Hook up the functionality
hookupButton();
}
```

If you'd prefer to construct your layout in code, you can do so just as you would for an Activity. Listing 4-9 shows the ClearableEditText constructor overridden to create the same UI defined in the XML used in Listing 4-8.

# LISTING 4-9: Creating a compound View layout in code

![](bbox=[0.045, 0.425, 0.105, 0.485])

```
public ClearableEditText(Context context) {
    super(context);

    // Set orientation of layout to vertical
    setOrientation(LinearLayout.VERTICAL);

    // Create the child controls.
    editText = new EditText(getContext());
    clearButton = new Button(getContext());
    clearButton.setText("Clear");

    // Lay them out in the compound control.
    int lHeight = LayoutParams.WRAP_CONTENT;
    int lWidth = LayoutParams.FILL_PARENT;
    addView(editText, new LinearLayout.LayoutParams(lWidth, lHeight));
    addView(clearButton, new LinearLayout.LayoutParams(lWidth, lHeight));

    // Hook up the functionality
    hookupButton();
}
```

Once the View layout has been constructed you can hook up the event handlers for each child control to provide the functionality you need. In this next snippet the hookupButton method is filled in to clear the Edit Text when the Button is pressed.

```
private void hookupButton() {
    clearButton.setOnClickListener(new Button.OnClickListener() {
    public void onClick(View v) {
    editText.setText("");
    }
    });
}
```