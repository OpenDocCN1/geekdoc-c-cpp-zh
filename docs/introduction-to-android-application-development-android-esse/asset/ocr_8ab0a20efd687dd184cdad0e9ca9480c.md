![](bbox=[0.225, 0.105, 0.835, 0.495])

Figure 7.4 A long press on an EditText control typically launches a context menu for selections, cutting, and copying. (The Paste option appears when you have copied text.)

# Constraining User Input with Input Filters

There are times when you don't want the user to type just anything. Validating input after the user has entered something is one way to do this. However, a better way to avoid wasting the user's time is to filter the input. The EditText control provides a way to set an InputFilter that does only this.

The Android SDK provides some InputFilter objects for use. InputFilter objects enforce such rules as allowing only uppercase text and limiting the length of the text entered. You can create custom filters by implementing the InputFilter interface, which contains the single method called filter(). Here is an example of an EditText control with two built-in filters that might be appropriate for a two-letter state abbreviation:

```
final EditText text_filtered = (EditText) findViewById(R.id.input_filtered);
text_filtered.setFilters(new InputFilter[] {
    new InputFilter.AllCaps(),
    new InputFilter.LengthFilter(2)
});
```