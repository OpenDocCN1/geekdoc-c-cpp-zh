```
<h1>NFC North Division Standings: Make your prediction</h1>
<ol id="teams">
<li id="teams_0">Green Bay Packers</li>
<li id="teams_1">Chicago Bears</li>
<li id="teams_2">Minnesota Vikings</li>
<li id="teams_3">Detroit Lions</li>
</ol>
```

# Example 10.36 Sortable list updated HTML code

Often you'd like to make sortable lists that can grow and shrink through the addition and removal of li elements via DOM manipulations. If you try to implement this using what we've learned so far, you may run into some strange errors: some list items may no longer become draggable, or some items won't let you drag other items around them. This is due to yet another Scriptaculous quirk: every time you modify a sortable list or its elements in the DOM, you must call Sortable.create on the list again to maintain the correct sorting behavior.

Occasionally you may want to deactivate sorting on a list entirely. This can be accomplished by calling Sortable.destroy on the list.

```
Sortable.destroy(element or id);
```

# Example 10.37 Syntax template for deactivating sorting

# 10.2.3 Controls and Sounds

Controls are the last component of the Scriptaculous library we will examine. Scriptaculous supplies a handful of slick UI enhancements for input controls. Scriptaculous is not primarily a widget library, however, and we suggest you investigate a library such as Dijit if you're in need of additional interesting controls to your web site.

# Auto-Complete

Auto-complete is a feature for text input boxes that suggests possible "completions" for the values being typed in the box. The input box guesses what words the user might be trying to write and provides a dynamically changing drop-down menu of suggestions that the user may use to complete the field. Auto-complete is a great way to enhance UI: it helps reduce errors in typing and helps the user fill in the form or search box efficiently.

Scriptaculous offers a way to make a text box that auto-completes based on prefix strings. There are two ways it can fetch the auto-completion options: through a local array or through an Ajax request to a database, but we will only cover the local array in this text. To enable auto-completion for a text box, create an Autocompleter.Local object using the format shown in Example 10.38.

```
new Autocompleter.Local(
 element or id of text box,
 element or id of div,
 array of choices,
 {
 options
 });
```

# Example 10.38 Syntax template for auto-completing text box