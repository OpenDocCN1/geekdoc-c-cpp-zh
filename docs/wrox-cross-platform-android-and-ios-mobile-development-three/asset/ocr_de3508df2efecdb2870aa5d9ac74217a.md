```
textView.Editable = false;
textView.Text = "This is page one";
MyScrollView.AddSubview(textView);

frame.X = frame.Width + 1; ; // middle-most 'page'
textView = new UITextView (frame);
textView.Editable = false;
textView.Text = "This is page two";
MyScrollView.AddSubview(textView);

frame.X = frame.Width * 2 + 1 ; // right-most 'page'
textView = new UITextView (frame);
textView.Editable = false;
textView.Text = "This is page three";
MyScrollView.AddSubview(textView);
```

![](bbox=[0.058, 0.346, 0.646, 0.626])

FIGURE 4-7

# # UITextView

The `UITextView` class is similar to the `TextBox` familiar to WPF programmers — it provides editable (or read-only) scrollable multiline text display. You can specify the font, style, color, and alignment for the all the text in the view; however you cannot style individual words or characters. To display styled text you need to use the `UIWebView`. Unfortunately there is no built-in control for *editing* styled text (that is, that mixes fonts, colors, or sizes).

# # Read-Only Text View

To display multiple lines of text you can simply drag a `UITextView` onto your window or view in Interface Builder and type the text into the Attributes window. You can also create the `UITextView`