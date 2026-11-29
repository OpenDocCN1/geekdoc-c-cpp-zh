
| Type | Description | Appearance |
| :--- | :--- | :--- |
| email | An email address | [icon] email@example.com |
| number | An integer (or real number, if enabled) (can provide min, max, step attributes) | 12345 [spinner] |
| search | Text to be used as part of a search query | html5 input types |
| tel | A telephone number | +1-206-687-5309 |
| url | An internet address (URL) | http://webstepbook.com/ |

### Table 6.3 HTML5 new text box types

At the time this textbook was written, not all browsers (not even the most current versions) support these new HTML5 types of input well. But if you use these types on a browser that does not support them, the browser will just show a regular text box instead, so it is relatively safe to use them.

## 6.2.2 Checkboxes and Radio Buttons

| Element | input |
| :--- | :--- |
| Description | Checkbox (inline) |
| Syntax | `<input type="checkbox" name="name" /> text` |

Checkboxes and radio buttons allow the user to choose from a fixed set of options. Checkboxes are used when the options are independent and the user might want to choose none, one, or many of them. For example, photo hosting sites use checkboxes so the user can select to view color photos, black and white, or both. A check box is represented as an input tag with a type of checkbox. Example 6.6 demonstrates the use of check boxes.

```
<form action="http://www.webstepbook.com/params.php">
<div>
Font options:
<input type="checkbox" name="bold" /> Bold
<input type="checkbox" name="italic" checked="checked" /> Italic
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_230_0.png)

### Example 6.6 Check boxes

It may seem strange that so many different controls use the same input element in HTML. Why isn't there a checkbox element? It seems like the designers of forms (which were introduced in HTML 3 in 1996) didn't anticipate how widely they'd be used in the modern web, which is filled with interactive sites. Now we're stuck with these strange design decisions whenever we want to put controls on our page.

When a form with checkboxes is submitted, the browser finds all checkboxes that are checked, and submits them with a value of on. Checkboxes that are not checked are not included in the URL. For example, if the user has the Bold box checked and the Italic box unchecked and submits the form, the following URL and query string will be fetched:
http://www.webstepbook.com/params.php?bold=on
If both boxes are checked when the form is submitted, the query string would be the following:

http://www.webstepbook.com/params.php?bold=on&italic=on

The optional checked attribute specifies that a checkbox should be checked initially when the page appears. If you do not set the checked attribute, the box will be initially unchecked. Oddly, the only valid value for the checked attribute is "checked". In fact, there's no corresponding "unchecked" value or any way to specify an unchecked box. To be specific, if you set checked to have any value at all, it will check the box, but only checked="checked" is valid HTML. The only way to indicate an unchecked box is by the lack of the checked attribute.

The reason the attribute works this way is because in past versions of HTML, you just wrote checked, with no equals sign or quoted value. But in newer versions of HTML, every attribute needs to have a name, an equals sign, and a value in quotes. The preferred style is to set these attributes to values equal to their own names if you want to enable them. We'll see other such attributes later in the chapter, such as disabled and readonly.

| Element | input |
| :--- | :--- |
| Description | Radio button (inline) |
| Syntax | `<input type="radio" name="group" value="param" /> text` |

Radio buttons allow the user to choose one of a set of options. For example, a travel web site may use radio buttons to allow the user to select what kind of flight to search for, such as round-trip, one-way, or multi-city. A radio button is represented as an input tag with a type of radio.

The name attribute designates a group of buttons. Normally every control should have a unique name, but if you give several radio buttons the same name, the browser will ensure that only one radio button can be checked at a given time. Example 6.7 demonstrates the use of radio buttons.

```
<form action="http://www.webstepbook.com/params.php">
<div>
Text color:
<input type="radio" name="color" value="red" /> Red
<input type="radio" name="color" value="green" /> Green
<input type="radio" name="color" value="purple"
checked="checked" /> Purple
<input type="radio" name="color" value="blue" /> Blue
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_231_0.png)

### Example 6.7 Radio buttons

As with checkboxes, the optional checked attribute specifies that a radio button should be checked initially when the page appears. Since groups of radio buttons usually require exactly one choice to be selected at all times, it is usually a good idea to set a choice to be initially checked.

Common Error Forgetting value on radio buttons
The value attribute is optional on radio buttons, but without it, the buttons are not very useful. If you don't give values for each radio button in a group, then no matter which is checked when the form is submitted, the browser will submit that parameter with a value of on.

Consider the code of Example 6.8. If you test the form by submitting it to the server, you'll notice that no matter which credit card you choose, the value submitted to the server for the ccard query parameter is simply on. The server won't be able to tell which credit card the user selected.

```
<form action="http://www.webstepbook.com/params.php">
<div>
<input type="radio" name="ccard" /> Visa
<input type="radio" name="ccard" /> MasterCard
<input type="radio" name="ccard" /> Discover <br />
<input type="submit" />
</div>
</form>
```

### Example 6.8 Common error: Radio buttons without value attribute

This problem is solved using the value attribute. A control's value attribute represents the value that will be sent to the server for the corresponding query parameter when the form is submitted. The new version of the form shown in Example 6.9 submits the credit card data successfully.

```
<form action="http://www.webstepbook.com/params.php">
<div>
<input type="radio" name="ccard" value="visa" /> Visa
<input type="radio" name="ccard" value="mastercard" /> MasterCard
<input type="radio" name="ccard" value="discover" /> Discover
<br /> <input type="submit" />
</div>
</form>
```

### Example 6.9 Corrected error with value attributes

Notice that the value doesn't need to exactly match the text next to the radio button. It can be anything you like; whatever value you need to pass to the server.

## 6.2.3 Labels

| Element | label |
| Description | Clickable text label for a control (inline) |
| Syntax 1 | <label>control and label text</label> |
| Syntax 2 | <label for="id of control">label text</label> |

Radio buttons and check boxes usually come with a bit of text that describes the choice, as in the examples above. However, if you try clicking on that text, you'll notice that it doesn't cause the neighboring box or button to become checked. That's because the browser doesn't have any way of knowing that the text is connected to the button. If you want the browser to associate a piece of text with a nearby radio button or checkbox (and make it clickable), you must wrap that text with another element called label.

There are two ways to use the label element. The first is to nest the control element and the neighboring text within a <label> element, as shown in Example 6.10. Notice that you'll now be able to click the text and have it check the neighboring checkbox. Also notice that a label has no particular appearance on the page; it just displays the text inside it. The key aspect of the label is that the user can click it to activate the nearby control.

```
<form action="http://www.webstepbook.com/params.php">
<div>
    Font options:
    <label><input type="checkbox" name="bold" /> Bold</label>
    <label><input type="checkbox" name="italic" /> Italic</label>
    <input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_233_0.png)

### Example 6.10 Labels

The other way to use a label is to give each control an id attribute, like the ones we used previously with CSS. Then a label anywhere on the page can target that control by placing a for attribute inside it and giving that attribute the same value as the id of the control. The id doesn't need to be the same as the control's name, though it is in our example.

```
<form action="http://www.webstepbook.com/params.php">
<div>
    Font options:
    <input id="bold" type="checkbox" name="bold" />
    <label for="bold">Bold</label>
    <input id="italic" type="checkbox" name="italic" />
    <label for="italic">Italic</label> <br />
    <label for="bold">Click me to check the bold box too!</label> <br />
    <input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_233_1.png)

![](img/b9238616310716971170a44e5b96fc70_233_2.png)

### Example 6.11 Labels (second style)

(Jessica likes the second method because it doesn't really make semantic sense that a control be a child of a label, and because the label can then be anywhere on the page. Marty likes the first way because it is more concise and you don't have to use the id attribute on the controls. Both are correct usages and both are valid HTML, so choose the one you prefer.)

Even though the label element isn't required and controls still appear properly without it, we recommend always using the label element on your controls for the following reasons:

- *Functionality*: When the user clicks the label element text, the cursor will move to that choice and the associated control will be selected without having to click the control itself.
