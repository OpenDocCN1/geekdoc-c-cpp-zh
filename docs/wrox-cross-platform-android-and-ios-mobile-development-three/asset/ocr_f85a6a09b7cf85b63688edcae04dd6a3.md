because the item has to be in a group. To take care of this you need to make sure that the PSGroupSpecifier item is closed. You can do this by clicking the disclosure indicator by the item. Highlight the item, and you should see a plus icon on the far right. Clicking this adds a new item in the proper place.

Figure 8-6 shows the Property List Editor with the PSGroupSpecifier item closed and highlighted so that you can add a new item in the proper place.

![](bbox=[0.153, 0.225, 0.758, 0.488])

FIGURE 8-6

+   2. By default this new node has a type of String, but that isn’t what you want. Each item within a PreferenceSpecifiers array must be of the type Dictionary. You change this type by clicking the word String under Type and changing it to Dictionary.

+   3. Now you need to expand this new item so that you can add the proper child nodes to it, letting the Settings application know how this field should look and act. Click the disclosure icon beside the item so that it is pointing down. It won’t reveal anything yet because you don’t have any child nodes, but this enables the Add Child Node button. Click that button, and a new node then appears underneath your item. This new node has a type of String, and this time that is exactly what you want. Change the key to Type and change the value to PSTextFieldSpecifier, which is the way you tell the Settings application how you want the user to edit the setting — with a text field.

+   4. You need to define the label to be displayed beside the text field. Click the button with the plus icon to the right of the row to add another item to your dictionary. The key for this node should be Title. You can leave the type for this item as String. Move on over to the Value column and set it to Username.

+   5. Now click the plus button at the end of the row to add yet another item to your dictionary. Again, the first thing you do is change the key for this new entry. The key for this entry is key. This is that key that you will use with the NSUserDefaults class to retrieve and set the value for this setting. So you also need to give the key a value; for this example go with username.