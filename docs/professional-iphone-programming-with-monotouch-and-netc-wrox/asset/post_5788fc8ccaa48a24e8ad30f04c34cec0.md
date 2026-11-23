
because the item has to be in a group. To take care of this you need to make sure that the `PSGroupSpecifier` item is closed. You can do this by clicking the disclosure indicator by the item. Highlight the item, and you should see a plus icon on the far right. Clicking this adds a new item in the proper place.

Figure 8-6 shows the Property List Editor with the `PSGroupSpecifier` item closed and highlighted so that you can add a new item in the proper place.

![](img/8b5a616556444d23bb432b7d662a9d57_209_0.png)

### FIGURE 8-6

- 2. By default this new node has a type of `String`, but that isn't what you want. Each item within a `PreferenceSpecifiers` array must be of the type `Dictionary`. You change this type by clicking the word `String` under `Type` and changing it to `Dictionary`.

- 3. Now you need to expand this new item so that you can add the proper child nodes to it, letting the Settings application know how this field should look and act. Click the disclosure icon beside the item so that it is pointing down. It won't reveal anything yet because you don't have any child nodes, but this enables the Add Child Node button. Click that button, and a new node then appears underneath your item. This new node has a type of `String`, and this time that is exactly what you want. Change the key to `Type` and change the value to `PSTextFieldSpecifier`, which is the way to tell the Settings application how you want the user to edit the setting — with a text field.

- 4. You need to define the label to be displayed beside the text field. Click the button with the plus icon to the right of the row to add another item to your dictionary. The key for this node should be `Title`. You can leave the type for this item as `String`. Move on over to the Value column and set it to `Username`.

- 5. Now click the plus button at the end of the row to add yet another item to your dictionary. Again, the first thing you do is change the key for this new entry. The key for this entry is `key`. This is that key that you will use with the `NSUserDefaults` class to retrieve and set the value for this setting. So you also need to give the key a value; for this example go with `username`.

- 6. There are two more things that you will want to do with this text field. Because it is for usernames, turn off autocapitalization and autocorrection. As you know usernames are often case sensitive or words/phrases that the iPhone might try to autocorrect. You will want to keep both of these from happening to prevent frustrating your users.

- Add another child row to your PSTextFieldSpecifier item. This item needs a key of AutocapitalizationType and a value of none. This is the item that prevents the iPhone from trying to autocapitalize anything typed in this text field.

- Finally, the last item that you need for this field will need a key of AutocorrectionType and a value of no. This item prevents the iPhone from trying to auto-correct any words or phrases that may appear in this text field.

Figure 8-7 shows the Property List Editor with the PSTextFieldSpecifier that creates a text field within the Settings application with the label “Username.” Figure 8-8 shows the visual result.

![](img/8b5a616556444d23bb432b7d662a9d57_210_0.png)

### FIGURE 8-7

## Adding a Secure Text Field

You have learned the basics that go into creating a text field for the Settings application. There is only one difference between a regular text field and a secure field, so luckily you can copy and paste the item you just created. Highlight the item and hit Command-C, then hit Command-V to paste it in. You then see a new item has been created that has all the child nodes of the text field item you just created. First you need to change the title value to Password and the key value to password.

To make this a secure text field you need to add one more child node to this field. It needs to have the key of isSecure. You need to change its type from String to Boolean. Notice that instead of a string for the value you have a checkmark instead: Checked is for true, and unchecked is for false.

![](img/8b5a616556444d23bb432b7d662a9d57_210_1.png)

### FIGURE 8-8

Figure 8-9 shows the Property List Editor with a PSTextFieldSpecifier that will create a secure text field within the Settings application with the label “Password.” Figure 8-10 shows the visual result.

![](img/8b5a616556444d23bb432b7d662a9d57_211_0.png)

### FIGURE 8-9

![](img/8b5a616556444d23bb432b7d662a9d57_211_1.png)

### FIGURE 8-10

## Adding a MultiValue Field

The MultiValue field allows your users to select from a set of predefined choices. It presents a row with a disclosure indicator that leads to the available choices.

- 1. You start off like you did with the other elements by adding a child row to the PreferenceSpecifiers node. Click the disclosure button of the last item created so that it is closed and click the plus button on the end of the row. The newly created child row needs to have a key of Type and a value of PSSMultiValueSpecifier.

- 2. Add a second row with a key of Title and a value of Service.

- 3. Create a third row with a key of Key and a value of service.

- 4. Now you come to the part where you actually establish the values that are going to be displayed and stored. This is accomplished with two different arrays: one that has the value that is displayed to the user and one that has the value that is actually stored. This is so that you can provide the user with some very friendly text, while behind the scenes you are storing a number or an internal ID that might not be as friendly to display. The great thing is if you want the titles and the values to be the same, you can just create one array and copy and paste! Add another child item to your current item. This item needs to have a key of Values and a type of Array. Under this item you need to create the nodes to hold the actual values. For this example all the nodes are going to be String, and they are going to have the values Twitter, Facebook, and Email. Because you want to display to the user the same values that you are storing you can copy this item, paste it, and change its key name to Titles.

- 5. A MultiValue field has to have one and only one value, so the last thing you need to do for this field is to set a default value if no value has been selected. To do this you add a new child item to the PSSMultiValueSpecifier item and you give it a key of DefaultValue and a value of Twitter. The value that you give in DefaultValue must be a valid value from the Values array (not the Titles array if they are different).

Figure 8-11 shows the Property List Editor with a PSSMultiValueSpecifier that creates a selection of sharing services (Twitter, Facebook, Email) that the user can choose from. Figures 8-12 and 8-13 show the visual result.

![](img/8b5a616556444d23bb432b7d662a9d57_212_0.png)

### FIGURE 8-11

![](img/8b5a616556444d23bb432b7d662a9d57_212_1.png)

![](img/8b5a616556444d23bb432b7d662a9d57_212_2.png)

### FIGURE 8-12

### FIGURE 8-13

## Adding a Toggle Switch

The next item you need to get from the user is a Boolean value that indicates whether the app shares with friends. To capture a Boolean value in your preferences, you are going to tell the Settings application to use a UISwitch by adding another item to your PreferenceSpecifiers array with a type of PSToggleSwitchSpecifier.

- 1. Create a new child item, and change its type to dictionary.
- 2. Then add a child item to your newly created item. Give the child row a key of Type with the value of PSToggleSwitchSpecifier.
- 3. Add another child row with the key of Title and the value of Share With Friends.
- 4. Next, add a child row with the key of Key and the value of share.
    By default, a toggle switch causes a Boolean true or false to get saved into the user defaults. You can override this behavior and assign a different value to the on and off positions by specifying the optional keys TrueValue and FalseValue. You can assign strings, dates, or numbers to either the on position (TrueValue) or the off position (FalseValue) so that the Settings application stores the string you specify instead of just storing true or false. Set the on position to save the string Enabled and the off position to store Disabled.
- 5. You need to add two more children to this item: one with a key of TrueValue and a value of Enabled, and a second one with a key of FalseValue and a value of Disabled.
- 6. You have one more required item in this dictionary, which is the default value. If you had not supplied the optional FalseValue and TrueValue items, you would create a new row with a key of DefaultValue and change the type from string to Boolean. However, because you did add those two items, the value you put in DefaultValue has to match either the value passed in TrueValue or the one passed in FalseValue.
- 7. Most iPhone users are social media junkies, so enable sharing by default. Create one last child and give it a key of DefaultValue and a value of Enabled. Note that the string Enabled is what is going to be stored in the User Defaults, but the UISwitch still displays On/Off.

Figure 8-14 shows the Property List Editor with a PSToggleSwitchSpecifier that allows the user to turn on or off sharing. Figure 8-15 shows the visual result.

![](img/8b5a616556444d23bb432b7d662a9d57_213_0.png)

### FIGURE 8-14
