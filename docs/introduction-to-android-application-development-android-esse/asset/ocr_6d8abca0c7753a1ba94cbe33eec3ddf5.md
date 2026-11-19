(Continued)

```
android:layout_height="wrap_content" >
<RadioButton
    android:id="@+id/RadioButton01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 1" />
<RadioButton
    android:id="@+id/RadioButton02"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 2" />
<RadioButton
    android:id="@+id/RadioButton03"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 3" />
<RadioButton
    android:id="@+id/RadioButton04"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 4" />
</RadioGroup>
```

You can handle actions on these RadioButton objects through the RadioGroup object. The following example shows registering for clicks on the RadioButton objects within the RadioGroup, and setting the text of a TextView called TextView01, which is defined elsewhere in the layout file:

```
final RadioGroup group = (RadioGroup) findViewById(R.id.RadioGroup01);
final TextView tv = (TextView) findViewById(R.id.TextView01);
group.setOnCheckedChangeListener(new RadioGroup.OnCheckedChangeListener() {
    public void onCheckedChanged(RadioGroup group, int checkedId) {
        if (checkedId == -1) {
            RadioButton rb = (RadioButton) findViewById(checkedId);
            if (rb != null) {
                tv.setText("You chose: " + rb.getText());
            }
        }
    }
});
```