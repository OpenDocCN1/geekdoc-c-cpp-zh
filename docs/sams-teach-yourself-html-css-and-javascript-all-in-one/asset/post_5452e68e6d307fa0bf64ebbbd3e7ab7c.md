
```
<input type="checkbox" name="liked_site" value="yes" /> I really like
your Web site.<br />
<input type="checkbox" name="best_site" value="yes" /> One of the best
Sites I've seen.<br />
<input type="checkbox" name="my_site_sucks" value="yes" /> I sure wish my
site looked as good as yours.<br />
<input type="checkbox" name="am_dense" value="yes" /> I have no taste and
I'm pretty dense, so your site didn't do much for me.<br />
```

In the previous check boxes, the variable name of the first check box is "liked_site" and the value (if checked) is "yes".

> CAUTION XHTML requires all attributes to have an equal sign followed by a value. This explains why checked="checked" is used to indicate that a check box is checked (as opposed to just checked). This rule applies to all Boolean attributes (true/false, on/off, yes/no, and so on) that you might come across in HTML.

If you want a check box to be checked by default when the form is rendered by the web browser, include the checked attribute. For example, the following code creates two check boxes and the first is checked by default:

```
<input type="checkbox" name="website_response[]" value="I really like your Web site." checked="checked" /> I really like your Web site.<br />
<input type="checkbox" name="website_response[]" value="One of the best sites I've seen." /><br />
```

The check box labeled "I really like your site." is checked by default in this example. The user would have to click the check box to indicate they had another opinion of your site. The check box marked "One of the best I've seen." would be unchecked to begin with, so the user would have to click it to turn it on. Check boxes that are not selected do not appear in the form output at all.

If you want to handle values from the checkbox object in JavaScript, the object has the following four properties:

- name is the name of the check box and also the object name.
- value is the "true" value for the check box—usually on. This value is used by server-side programs to indicate whether the check box was checked. In JavaScript, you should use the checked property instead.
- defaultChecked is the default status of the check box, assigned by the checked attribute in HTML.
- checked is the current value. This is a Boolean value: true for checked and false for unchecked.

To manipulate the check box or use its value, you use the checked property. For example, this statement turns on a check box called same_address in a form named order:

```
document.order.same_address.checked = true;
```

The check box has a single method: click(). This method simulates a click on the box. It also has a single event, onClick, which occurs whenever the check box is clicked. This happens whether the box was turned on or off, so you'll need to examine the checked property via JavaScript to see what action really happened.

## Radio Buttons

Radio buttons, for which only one choice can be selected at a time, are almost as simple to implement as check boxes. The simplest use of a radio button is for yes/no questions or for voting when only one candidate can be selected.

To create a radio button, just use type="radio" and give each option its own <input /> tag. Use the same name for all the radio buttons in a group, but don't use the [] that you used with the check box:

```
<input type="radio" name="vote" value="yes" checked="checked" /> Yes<br />
<input type="radio" name="vote" value="no" /> No <br />
```

The value can be any name or code you choose. If you include the checked attribute, that button is selected by default. No more than one radio button with the same name can be checked.

When designing your form and choosing between checkboxes and radio buttons, ask yourself, "Is the question being asked one that could be answered only one way?" If so, use a radio button.

As for scripting, radio buttons are similar to check boxes, except that an entire group of them shares a single name and a single object. You can refer to the following properties of the radio object:

- name is the name common to the radio buttons.
- length is the number of radio buttons in the group.

To access the individual buttons in JavaScript, you treat the radio object as an array. The buttons are indexed, starting with 0. Each individual button has the following properties:

- value is the value assigned to the button.
- defaultChecked indicates the value of the checked attribute and the default state of the button.
- checked is the current state.

NOTE
Radio buttons are named for their similarity to the buttons on old pushbutton radios. Those buttons used a mechanical arrangement so that when you pushed one button in, the others popped out.

For example, you can check the first radio button in the radio1 group on the form1 form with this statement:
document.form1.radio1[0].checked = true;

However, if you do this, be sure you set the other values to false as needed.
This is not done automatically. You can use the click() method to do both
of these in one step.

Like a check box, radio buttons have a click() method and an onClick
event handler. Each radio button can have a separate statement for this
event.

## Selection Lists

Both scrolling lists and pull-down pick lists are created with the <select> tag.
You use this tag together with the <option> tag, as the following example
shows (taken from Listing 26.1):

```html
<select size="3" name="sales">
<option value="Millions, for sure." selected="selected">Millions,
for sure.</option>
<option value="100,000+" (would be Obama's favorite)>100,000+
(would be Obama's favorite)</option>
<option value="Thousands (an under-appreciated classic)">Thousands
(an under-appreciated classic)</option>
<option value="Very few: not banal enough for today's public">Very
few: not banal enough for today's public</option>
<option value="Sell? None. Everyone will download it for free.">Sell?
None. Everyone will download it for free.</option>
</select>
```

No HTML tags other than <option> and </option> should appear between the <select> and </select> tags.

**TIP**
If you leave out the size attribute or specify size="1", the list creates a drop-down pick list. Pick lists don't allow for multiple choices; they are logically equivalent to a group of radio buttons. The following example shows another way to choose yes or no for a question:
```html
<select name="vote">
<option value="yes">Yes</option>
<option value="no">No</option>
</select>
```

Unlike the text input type, the size attribute here determines how many
items show at once on the selection list. If size="2" were used in the preceding code, only the first two options would be visible and a scrollbar
would appear next to the list so the user could scroll down to see the third
option.

Including the multiple attribute enables users to select more than one
option at a time; the selected attribute makes an option initially selected by
default. When the form is submitted, the text specified in the value attribute
for each option accompanies the selected option.

The object for selection lists is the select object. The object itself has the following properties:

- name is the name of the selection list.
- length is the number of options in the list.
- options is the array of options. Each selectable option has an entry in this array.
- selectedIndex returns the index value of the currently selected item. You can use this to check the value easily. In a multiple-selection list, this indicates the first selected item.

The options array has a single property of its own, length, which indicates the number of selections. In addition, each item in the options array has the following properties:

- index is the index into the array.
- defaultSelected indicates the state of the selected attribute.
- selected is the current state of the option. Setting this property to true selects the option. The user can select multiple options if the multiple attribute is included in the <select> tag.
- name is the value of the name attribute. This is used by the server.
- text is the text that is displayed in the option.

The select object has two methods—blur() and focus()—which perform the same purposes as the corresponding methods for text objects. The event handlers are onBlur, onFocus, and onChange, also similar to other objects.

Reading the value of a selected item is a two-step process. You first use the selectedIndex property, and then use the value property to find the value of the selected choice. Here's an example:

```
ind = document.mvForm.choice.selectedIndex;
val = document.mvForm.choice.options[ind].value;
```

This uses the ind variable to store the selected index, and then assigns the val variable to the value of the selected choice. Things are a bit more complicated with a multiple selection; you have to test each option's selected attribute separately.

NOTE

You can change selection lists dynamically—for example, choosing a product in one list could control which options are available in another list. You can also add and delete options from the list.
