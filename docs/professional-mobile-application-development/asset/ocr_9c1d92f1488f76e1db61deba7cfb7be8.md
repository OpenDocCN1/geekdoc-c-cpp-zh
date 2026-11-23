# Layout:

```
<EditText
    android:id="@+id/txtUsername"
    android:hint="Username"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content" />
```

# Code:

```
EditText txtUserName = (EditText) findViewById(R.id.txtUsername);
String username = txtUserName.getText().toString();
```

+   > CheckBox: This is a standard checkbox element.

# Layout:

```
<CheckBox android:id="@+id/checkbox"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="CheckBox Text" />
```

# Code:

```
final CheckBox checkbox = (CheckBox) findViewById(R.id.checkbox);
checkbox.setOnClickListener(new OnClickListener() {
    public void onClick(View v) {
        if (((CheckBox) v).isChecked()) {
            //It's Checked
        }
        else {
            //Not Checked
        }
    }
});
```

+   > RadioButton: This is a standard radio button element. To really get the most bang for your buck, though, you need a RadioGroup.

# Layout:

```
<RadioGroup
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">
    <RadioButton android:id="@+id/radio_uno"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="1 - Uno" />
    <RadioButton android:id="@+id/radio_dos"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="2 - Dos" />
</RadioGroup>
```