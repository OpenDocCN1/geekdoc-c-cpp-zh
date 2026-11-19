
height, padding, and visibility can be applied to the object. However, because this is a text-displaying control, you can apply many other TextView attributes to control behavior and how the text is viewed in a variety of situations.

First, though, let's see how to put some quick text up on the screen. <TextView> is the XML layout file tag used to display text on the screen. You can set the android:text property of the TextView to be either a raw text string in the layout file or a reference to a string resource.

Here are examples of both methods you can use to set the android:text attribute of a TextView. The first method sets the text attribute to a raw string; the second method uses a string resource called sample_text, which must be defined in the strings.xml resource file.

```
<TextView
    android:id="@+id/TextView01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Some sample text here"/>
<TextView
    android:id="@+id/TextView02"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/sample_text"/>
```

To display this TextView on the screen, all your Activity needs to do is call the setContentView() method with the layout resource identifier where you defined the preceding XML shown. You can change the text displayed programmatically by calling the setText() method on the TextView object. Retrieving the text is done with the getText() method.

Now let's talk about some of the more common attributes of TextView objects.

## Configuring Layout and Sizing

The TextView control has some special attributes that dictate how the text is drawn and flows. You can, for instance, set the TextView to be a single line high and a fixed width. If, however, a string of text is too long to fit, the text truncates abruptly. Luckily, there are some attributes that can handle this problem.

> **Tip**
> When looking through the attributes available to TextView objects, you should be aware that the TextView class contains all the functionality needed by editable controls. This means that many of the attributes apply only to input fields, which are used primarily by the subclass EditText object. For example, the autoText attribute, which helps the user by fixing common spelling mistakes, is most appropriately set on editable text fields (EditText). There is no need to use this attribute normally when you are simply displaying text.

The width of a `TextView` can be controlled in terms of the ems measurement rather than in pixels. An *em* is a term used in typography that is defined in terms of the point size of a particular font. (For example, the measure of an em in a 12-point font is 12 points.) This measurement provides better control over how much text is viewed, regardless of the font size. Through the ems attribute, you can set the width of the `TextView`. Additionally, you can use the `maxEms` and `minEms` attributes to set the maximum width and minimum width, respectively, of the `TextView` in terms of ems.

The height of a `TextView` can be set in terms of lines of text rather than pixels. Again, this is useful for controlling how much text can be viewed regardless of the font size. The `lines` attribute sets the number of lines that the `TextView` can display. You can also use `maxLines` and `minLines` to control the maximum height and minimum height, respectively that the `TextView` displays.

Here is an example that combines these two types of sizing attributes. This `TextView` is two lines of text high and 12 ems of text wide. The layout width and height are specified to the size of the `TextView` and are required attributes in the XML schema:

```
<TextView
    android:id="@+id/TextView04"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:lines="2"
    android:ems="12"
    android:text="@string/autolink_test"/>
```

Instead of having the text only truncate at the end, as happens in the preceding example, we can enable the `ellipsize` attribute to replace the last couple of characters with an ellipsis (...) so the user knows that not all text is displayed.

## Creating Contextual Links in Text

If your text contains references to email addresses, Web pages, phone numbers, or even street addresses, you might want to consider using the attribute `autolink` (see Figure 7.1). The `autolink` attribute has six values that you can use. When enabled, these `autolink` attribute values create standard Web-style links to the application that can act on that data type. For instance, setting the attribute to `web` automatically finds and links any URLs to Web pages.

Your text can contain the following values for the `autolink` attribute:

- **none**: disables all linking
- **web**: enables linking of URLs to Web pages
- **email**: enables linking of email addresses to the mail client with the recipient filled in
- **phone**: enables linking of phone numbers to the dialer application with the phone number filled in, ready to be dialed

![](img/931f28a06e14c31e8292242490ebd567_186_0.png)

Figure 7.1 Three TextView types: Simple, autoLink none (not clickable), and autoLink all (clickable).

- **map**: enables linking of street addresses to the map application to show the location
- **all**: enables all types of linking

Turning on the autoLink feature relies on the detection of the various types within the Android SDK. In some cases, the linking might not be correct or might be misleading. Here is an example that links email and Web pages, which, in our opinion, are the most reliable and predictable:

```
<TextView
    android:id="@+id/TextView02"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/autoLink_test"
    android:autoLink="webMail" />
```

Two helper values are available for this attribute as well. You can set it to none to make sure no type of data is linked. You can also set it to all to have all known types linked. Figure 7.2 illustrates what happens when you click these links. The default for a TextView is not to link any types. If you want the user to see the various data types highlighted, but you don’t want the user to click them, you can set the linksClickable attribute to false.

![](img/931f28a06e14c31e8292242490ebd567_187_0.png)

Figure 7.2 Clickable autolinks: a URL launches the browser, a phone number launches the dialer, and a street address launches Google Maps.

## Retrieving Data from Users with Text Fields

The Android SDK provides a number of controls for retrieving data from users. One of the most common types of data that applications often need to collect from users is text. One frequently used text field control to handle this type of job is the EditText control.

### Retrieving Text Input Using EditText Controls

The Android SDK provides a convenient control called EditText to handle text input from a user. The EditText class is derived from TextView. In fact, most of its functionality is contained within TextView, but is enabled when created as an EditText. The EditText object has a number of useful features enabled by default, many of which are shown in Figure 7.3.

First, though, let's see how to define an EditText control in an XML layout file:

```xml
<EditText
    android:id="@+id/EditText01"
    android:layout_height="wrap_content"
    android:hint="type here"
    android:lines="4"
    android:layout_width="match_parent"/>
```

![](img/931f28a06e14c31e8292242490ebd567_188_0.png)

Figure 7.3 Various styles of EditText, Spinner, and Button controls.

This layout code shows a basic EditText element. There are a couple of interesting things to note. First, the hint attribute puts some text in the edit box that goes away when the user starts entering text (run the sample code to see an example of a hint in action). Essentially, this gives a hint to the user as to what should go there. Next is the lines attribute, which defines how many lines tall the input box is. If this is not set, the entry field grows as the user enters text. However, setting a size allows the user to scroll within a fixed size to edit the text. This also applies to the width of the entry.

By default, the user can perform a long press to bring up a context menu. This provides some basic copy, cut, and paste operations to the user as well as the ability to change the input method and add a word to the user’s dictionary of frequently used words (shown in Figure 7.4). You do not need to provide any additional code for this useful behavior to benefit your users. You can also highlight a portion of the text from code. A call to setSelection() does this, and a call to selectAll() highlights the entire text entry field.

The EditText object is essentially an editable TextView. This means that you can read text from it in the same way as you did with TextView by using the getText() method. You can also set initial text to draw in the text entry area using the setText() method.
