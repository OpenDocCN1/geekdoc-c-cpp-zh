

## Example 6.3 Basic form with value attributes

```html
<form action="http://www.google.com/search">
<div>
Type your Google query:
<input name="q" value="Captain Planet" />
<input type="submit" value="Search Google" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_226_0.png)

| Attribute | Value(s) | Description |
|---|---|---|
| type | button, checkbox, file, hidden, password, radio, reset, submit, text, ... | type of control |
| name | text | control's parameter name (should be unique) |
| value | text | control's "value" (control-dependent); e.g., when used on a text box, specifies initial text |

## Table 6.1 Common input attributes

```html
<input name="q" value="Captain Planet" />
```

![](img/b9238616310716971170a44e5b96fc70_226_1.png)

The message text, input text box, and Submit Query button in our forms all appear on the same line, even though they are separated by line breaks in the HTML source code. UI controls are inline elements, so they must be nested in a proper block element for the page to be valid HTML. The form isn't a valid block element for directly storing inline content, so you need to put the controls into some other element. We chose to place the controls into a `div` inside the form.

## Self-Check

- 1. What URL and query string would be used to fetch Google's search results for the term "McCain"? What URL would fetch results for "Palin" starting with result #5?
- 2. What is the difference between the name and id attributes on a form control? Can an id substitute for a name?
- 3. What does the value attribute do when used on a text box control? On a submit button?

## 6.2 Form Controls

There are a number of HTML elements that represent user interface controls or widgets in a form. These controls allow the user to enter information that will be sent to a web server. The controls we cover in this section are buttons, radio buttons, check boxes, drop-down menus, list boxes, text boxes, and text areas. These controls are depicted in Figure 6.1.

| Control | Example |
|---|---|
| Text Box | Enter your name here |
| Text Area | Type your comments here. |
| Button | Push my buttons! |
| Check Boxes | Morning Afternoon Evening |
| Radio Buttons | Pick up Delivery |
| Drop-down Menu | The Godfather |
| List Box | Brooklyn Manhattan Queens |

Figure 6.1 HTML user interface controls

In all of the examples in this section, we'll have our forms use an action URL of http://www.webstepbook.com/params.php. This is a page set up by the authors that simply echoes all query parameters that were sent to it.

### 6.2.1 Text Boxes

| Element | input |
|---|---|
| Description | Box for entering a single line of text (inline) |
| Syntax | <input type="text" name="name" attributes /> |

The simplest kind of form input is a text box that lets the user enter text input like a street address, name, or ZIP code. HTML has two types of text entry boxes: A single-line text box and a multi-line text area.

As we've already seen, a text box is created using the input element. Though it is not required, the tag's type attribute should be set to text to indicate a text box. We'll also give the tag a name attribute with a unique value.

A text box can specify additional attributes in its input tag. The value attribute specifies any initial text you want in the box. The size attribute designates how many characters long the text box should appear on the screen. The user can still type in more than size characters, but some text will scroll out of view if the user types too many. The maxlength attribute constrains the maximum number of characters the user can enter into the text box.

Table 6.2 lists the useful attributes for text boxes. Several useful attributes have been introduced in HTML5, such as the ability to put a light "placeholder" text into the box before the user begins typing, the ability to initially give keyboard focus to a particular form field, or to indicate that a given field is required or match a certain text pattern. In older browsers, these new attributes are ignored. (We'll discuss some of these attributes, the ones for validating input, in the chapter on web security.)

| Attribute | Value(s) | Description |
| :--- | :--- | :--- |
| value | text | initial text to appear in text box |
| size | integer | visible length of text box, in characters |
| maxlength | integer | maximum number of chars that may be typed into text box |
| autocomplete | on, off | whether to offer suggestions of text to auto-complete the field |
| autofocus | autofocus | makes control initially receive keyboard focus |
| novalidate | novalidate | indicates browser should not check value before submitting |
| placeholder | text | a hint or example of what the user should type; shows up as light gray text that disappears when user clicks on the field |
| pattern | regular expr. | a regular expression indicating what input is valid (seen later) |
| required | required | whether browser should display an error if this is left blank |

Table 6.2 Attributes for text boxes

Example 6.4 demonstrates two text boxes, one with several additional attributes set.

```html
<form action="http://www.webstepbook.com/params.php">
<div>
ID number:
<input type="text" name="idnumber" /> <br />
First name:
<input type="text" name="fname" size="30"
maxlength="20" value="Jethro" />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_228_0.png)

Example 6.4 Text boxes

Recall that text boxes, like all other UI controls, are inline elements. If we want them on separate lines, we must separate them with br tags or enclose them in separate block elements such as divs.

| Element | textarea |
| :--- | :--- |
| Description | Box for entering multiple lines of text (inline) |
| Syntax | `<textarea name="name" rows="height" cols="width">`<br>initial text<br>`</textarea>` |

If you would like to allow the user to enter more than one line of text, use the textarea element. Unlike an input tag, textarea is not self-closing. Despite its multiple lines and potentially large size, a textarea is considered an inline element and must be enclosed in a proper block element; for example, a textarea cannot be placed directly inside the page's body.

Any text placed between the opening <textarea> and closing </textarea> tags will appear as the initial text in the area when the page loads. If no text is written, the text area will be initially blank.

The rows and cols attributes designate how many rows and columns the text area should be. These are not hard limits on the amount of text that can occupy the text area; if more text is typed, a scrollbar appears.

Example 6.5 demonstrates a text area. Notice that the closing </textarea> tag is not indented. This is because if you do indent it, that whitespace becomes part of the initial text inside the text area. If you don't want this, you must not indent the closing tag.

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Comments: <br />
<textarea name="comments" rows="4" cols="20">
Type your comments here.
</textarea> <br />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_229_0.png)

## Example 6.5 Multi-line text area

By default the words in a textarea wrap to the next line if it becomes too long. There is not actually any standards-compliant way to turn this off; currently you must use the non-standard wrap="off" attribute in the textarea tag.

HTML5 introduces many new types of specialized text boxes designed for entering specific kinds of text. You can request these by giving the input tag a type attribute set to one of the values shown in Table 6.3. Most of them look and act the same as a normal text box, except that the browser will try to constrain the text typed by the user to make sure that it is valid for the given kind of input. For example, the email type restricts the user to entering email addresses and the number type restricts the input to numbers (on some browsers, it provides up/down arrows to cycle through the numbers).

```html
<input type="email" />
<input type="number" min="1" max="100" />
<input type="number" min="0.0" max="4.0" step="0.1" /> <!-- real numbers -->
```

