The code in Listing 26.1 uses a <form> tag that contains quite a few <input /> tags. Each <input /> tag corresponds to a specific user input component, such as a check box or radio button. The input, select, and text area elements contain borders in the style sheet, so it is easy to see the outline of the elements in the form. Keep in mind that you can apply all sorts of CSS to those elements.

The next few sections dig into the <input /> and other form-related tags in detail.

# Accepting Text Input

To ask the user for a specific piece of information within a form, use the <input /> tag. This tag must fall between the <form> and </form> tags, but it can be anywhere on the page in relation to text, images, and other HTML tags. For example, to ask for someone's name, you could type the following text followed immediately by an <input /> field:

```
<p>What's your name? <input type="text" size="50" maxlength="100" name="user_name" />?</p>
```

The type attribute indicates what type of form element to display—a simple, one-line text entry box in this case. (Each element type is discussed individually in this chapter.)

The size attribute indicates approximately how many characters wide the text input attribute should be. If you are using a proportionally spaced font, the width of the input will vary depending on what the user enters. If the input is too long to fit in the box, most web browsers will automatically scroll the text to the left.

The maxlength attribute determines the number of characters the user is allowed to type into the text box. If a user tries to type beyond the specified length, the extra characters won't appear. You can specify a length that is longer, shorter, or the same as the physical size of the text box. The size and maxlength attributes are used only for type="text" because other input types (check boxes, radio buttons, and so on) have fixed sizes.

# Naming Each Piece of Form Data

No matter what type an input element is, you must give a name to the data it gathers. You can use any name you like for each input item, as long as each one on the form is different (except in the case of radio buttons and

> **TIP**
> 
> If you want the user to enter text without the text being displayed on the screen, you can use `<input type="password" />` instead of `<input type="text" />`. Asterisks (*) are displayed in place of the text the user types. Play with the `size` and `maxlength` attributes and name attributes work exactly the same as for `type="password"` as they do for `type="text"`. Keep in mind that this technique for hiding a password provides only visual protection; there is no encryption or other protection associated with the password being transmitted.