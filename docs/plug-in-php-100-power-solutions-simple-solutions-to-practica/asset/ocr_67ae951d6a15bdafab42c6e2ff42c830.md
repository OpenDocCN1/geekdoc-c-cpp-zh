# Variables, Arrays, and Functions

| left | The object's style.left property |
| --- | --- |
| top | The object's style.top property |
| visibility | The object's style.visibility property |
| color | The object's style.color property |
| backgroundColor | The object's style.backgroundColor property |
| display | The object's style.display property |
| opacity | The object's style.opacity property |
| MozOpacity | The object's style.MozOpacity property |
| KhtmlOpacity | The object's style.KhtmlOpacity property |
| filter | The object's style.filter property |
| zIndex | The object's style.zIndex property |

# How It Works

This plug-in reverses the action of the SaveState() plug-in by retrieving the values saved in the properties, beginning with the string 'Save_', and restoring them. If there are any additional properties you need to save and restore, they are very easy to add to these functions.

# How To Use It

To use it, just pass this plug-in the ID of an object whose state has already been saved, like this:

```
RestoreState('myobject')
```

The following example extends the previous plug-in to both create a div and then change it twice, the first time by modifying a few of its style properties and the second to change it back by calling RestoreState(). In between, the JavaScript alert() function is called to give you a chance to view the screen before moving on:

```
<div id="mydiv">Example Text</div>
<script>
window.onload = function(){
    S('mydiv').width    = Px(200)
    S('mydiv').height   = Px(100)
    S('mydiv').backgroundColor = 'green'
    S('mydiv').color    = 'white'
    S('mydiv').position = 'absolute'

    SaveState('mydiv')
}

alert('Click OK to see some changes')
```