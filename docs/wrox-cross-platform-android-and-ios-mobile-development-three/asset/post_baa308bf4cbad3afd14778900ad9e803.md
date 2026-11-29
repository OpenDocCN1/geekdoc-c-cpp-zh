
Figure 8-9 shows the Property List Editor with a PSTextFieldSpecifier that will create a secure text field within the Settings application with the label “Password.” Figure 8-10 shows the visual result.

![](img/8f0825854326e68f873b72966000c7ec_211_0.png)

![](img/8f0825854326e68f873b72966000c7ec_211_1.png)

## Adding a MultiValue Field

The MultiValue field allows your users to select from a set of predefined choices. It presents a row with a disclosure indicator that leads to the available choices.

- 1. You start off like you did with the other elements by adding a child row to the PreferenceSpecifiers node. Click the disclosure button of the last item created so that it is closed and click the plus button on the end of the row. The newly created child row needs to have a key of Type and a value of PSMultiValueSpecifier.
- 2. Add a second row with a key of Title and a value of Service.
- 3. Create a third row with a key of Key and a value of service.
- 4. Now you come to the part where you actually establish the values that are going to be displayed and stored. This is accomplished with two different arrays: one that has the value that is displayed to the user and one that has the value that is actually stored. This is so that you can provide the user with some very friendly text, while behind the scenes you are storing a number or an internal ID that might not be as friendly to display. The great thing is if you want the titles and the values to be the same, you can just create one array and copy and paste! Add another child item to your current item. This item needs to have a key of Values and a type of Array. Under this item you need to create the nodes to hold the actual values. For this example all the nodes are going to be String, and they are going to have the values Twitter, Facebook, and Email. Because you want to display to the user the same values that you are storing you can copy this item, paste it, and change its key name to Titles.
- 5. A MultiValue field has to have one and only one value, so the last thing you need to do for this field is to set a default value if no value has been selected. To do this you add a new child item to the PSMultiValueSpecifier item and you give it a key of DefaultValue and a value of Twitter. The value that you give in DefaultValue must be a valid value from the Values array (not the Titles array if they are different).

Figure 8-11 shows the Property List Editor with a PSMultiValueFieldSpecifier that creates a selection of sharing services (Twitter, Facebook, Email) that the user can choose from. Figures 8-12 and 8-13 show the visual result.

| Key | Type | Value |
| :--- | :--- | :--- |
| Root | Dictionary | (1 item) |
| PreferenceSpecifiers | Array | (4 items) |
| Item 0 | Dictionary | (2 items) |
| Type | String | PSMultiValueFieldSpecifier |
| Title | String | Protocol |
| Key | String | protocol |
| DefaultValue | String | Twitter |
| Values | Array | (3 items) |
| Item 0 | String | Twitter |
| Item 1 | String | Facebook |
| Item 2 | String | Email |
| Titles | Array | (3 items) |
| Item 0 | String | Twitter |
| Item 1 | String | Facebook |
| Item 2 | String | Email |

### FIGURE 8-11

![](img/8f0825854326e68f873b72966000c7ec_212_0.png)

### FIGURE 8-12

![](img/8f0825854326e68f873b72966000c7ec_212_1.png)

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

![](img/8f0825854326e68f873b72966000c7ec_213_0.png)

## Adding a Slider

Your last item type is the slider like the one for the iPod volume control.

- 1. The slider does allow you to place a small graphic at the beginning and end of the slider, but not a label, so generally it’s a best practice to put a slider in its own `PSGroupSpecifier` with the Title key explaining to the users what setting they are changing. To save a little time you can just copy and paste the `PSGroupSpecifier` item that you created before. Now all you need to do is change the Title; for this example, change it to Refresh Rate.
- 2. You now need to add a sibling row to your newly created `PSGroupSpecifier`. Make sure that it is closed and click the plus button at the end of the row. Like with all items that hold your specifiers you need to change the type to a `Dictionary`.
- 3. Then add a child to this item, set its key to `Type`, and set the value to `PSSliderSpecifier`. This lets the Settings application know that it needs to use a `UISlider` to gather the input from the user for this setting.
- 4. You also need to add another child item with the key `Key` so that you can retrieve and update the value later. Set its value to `refreshRate`.
- 5. You can allow your user to select a value between a range of values you specify. For this instance, let the user select a value between 1 and 10. The `PSSliderSpecifier` also requires a default value. All of these values need to be stored as numbers instead of strings. So you need three more rows to handle all of these values. Give the first one a key of `DefaultValue` and a value of 6. Give the second one a key of `MinimumValue` and a value of 1, and give the final one a key of `MaximumValue` and a value of 10.
- 6. As mentioned earlier there is one more bit of customization that you can do to the `PSSliderSpecifier`: providing images for the `MinimumValue` and `MaximumValue`. You need two more child rows: one `MinimumValueImage` and another `MaximumValueImage`. For their keys you put the image name. You need to copy these image files into your `Settings.bundle` directory with your `Root.plist`.

![](img/8f0825854326e68f873b72966000c7ec_214_0.png)

### FIGURE 8-15

Figure 8-16 shows the Property List Editor with a `PSGroupSpecifier` that displays the label “Refresh Rate” for the `PSSliderSpecifier`, which allows the users to select at what rate they want their data refreshed. Figure 8-17 shows the visual result.
