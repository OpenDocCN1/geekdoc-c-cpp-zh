You must create an empty div that will store the auto-completion matches. Scriptaculous will insert a ul of possible matches into this div. To control its formatting, you must use CSS to style the list to make it look more presentable. The user can select items by pressing the up and down arrows, and each selected item is given a class of “selected” which you can style in your CSS to give a highlighting effect. Example 10.39 shows auto-completion for a list of bands from the 70s.

```
<input id="bands70s" size="40" type="text" />
<div id="bandlistarea"></div>
```

```
window.onload = function() {
new Autocompleter.Local(
"bands70s",
"bandlistarea",
["ABBA", "AC/DC", "Aerosmith", "America", "Bay City Rollers", ...],
{}
});
};
```

# Example 10.39 Auto-completing text box

# In-Place Editor

Scriptaculous provides functionality for in-place editing of text items; for example, when the user clicks text in a div, it turns into a text input box for changing that text. To make an element in-place editable, create a new Ajax.InPlaceEditor object using the syntax shown in Example 10.40.

```
new Ajax.InPlaceEditor(
element,
url,
{
options
}
);
```

# Example 10.40 Syntax template for in-place editable element

Scriptaculous will POST the changed content to the URL listed with a parameter called value when a user edits the item. There are several options described in the Scriptaculous documentation.

# Sound

Playing sounds can be cumbersome because it requires you to understand HTML tags for multi-media, and because it involves browser plugins for playing media types. Scriptaculous has a helpful Sound object to make this easier. It can play WAV, MP3, MIDI, and many other formats, limited only by the user’s browser and what types it supports. You have to upload your multimedia files to the web; it can’t play files on your local hard drive. Table 10.20 lists the methods.

| Method Name | Description |
| :--- | :--- |
| Sound.play("url"); | plays a sound or music file |
| Sound.disable(); | stops future sounds from playing (doesn't stop a sound currently playing) |
| Sound.enable(); | re-enables sound to be playable (after a call to Sound.disable()) |

# Table 10.20 Sound playing methods