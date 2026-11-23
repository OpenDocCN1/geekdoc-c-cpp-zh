```
Code:
private OnClickListener radioButtonOnClick = new OnClickListener() {
 public void onClick(View v) {
 RadioButton rb = (RadioButton) v;
 // Do with it what you will
 //rb.getText();
 }
 };

 //This assigns this event to the radio buttons.
 RadioButton radio_uno = (RadioButton) findViewById(R.id.radio_uno);
 RadioButton radio_dos = (RadioButton) findViewById(R.id.radio_dos);
 radio_uno.setOnClickListener(radio_listener);
 radio_dos.setOnClickListener(radio_listener);
```

Figure 6-16 shows all of the major UI widgets.

+   - ListView: This is the element you use if you want to show lists of data. You can overload its display and put lots of elements in each row, or you can just bind a text item and a value to each. The trick is using an ArrayAdapter<T> where T is the type of object that you want bound. Additionally, creating a layout XML for how you want each item displayed is a good strategy.

Layout:

```
<ListView
 android:id="@+id/listWords"
 android:layout_width="fill_parent"
 android:divider="#ddd"
 android:dividerHeight="1px"
 android:paddingLeft="10px"
 android:paddingBottom="60dp"
 android:layout_height="fill_parent" />
```

Code:

```
static final String[] words = new String[] { "Hello*", "World" };
 lstWords = (ListView)findViewById(R.id.listWords);
 lstWords.setAdapter(
 new ArrayAdapter<String>(this.getApplicationContext(), R.id.list_content, words));
```

# Basic Android Layouts and Views

+   - FrameLayout: This is very simplistic and can really contain only a single UI element. You can, in fact, have multiple elements but they overlap each other by default.

The example code shown here is rendered in Figure 6-17:

![](bbox=[0.61, 0.33, 0.88, 0.64])

FIGURE 6-16: Major UI elements all together