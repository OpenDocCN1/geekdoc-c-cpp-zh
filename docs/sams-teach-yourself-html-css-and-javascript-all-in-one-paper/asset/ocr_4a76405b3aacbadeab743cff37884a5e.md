```
<!DOCTYPE html>
<html>
<head>
</head>
<body>
<h1>Positioning Elements</h1>
<form action="" name="form1">
<div id="buttons">
<input type="button" name="left" value="Left"
onclick="pos(-1,0);" />
<input type="button" name="right" value="Right"
onclick="pos(1,0);" />
<input type="button" name="up" value="Up"
onclick="pos(0,-1);" />
<input type="button" name="down" value="Down"
onclick="pos(0,1);" />
<input type="button" name="hide" value="Hide"
onclick="hideSquare();" />
<input type="button" name="show" value="Show"
onclick="showSquare();" />
</div>
</form>
<hr />
<div id="square">
<p>This square is an absolutely positioned
layer that you can move using the buttons above.</p>
</div>
</body>
</html>
```

In addition to some basic HTML, Listing 15.4 contains the following:

+   - The `<script>` tag in the header reads a script called position.js, which is shown in Listing 15.5.
+   - The `<style>` section is a brief style sheet that defines the properties for the movable layer. It sets the position property to absolute to indicate that it can be positioned at an exact location, sets the initial position in the top and left properties, and sets border and background-color properties to make the layer clearly visible.
+   - The `<input>` tags within the `<form>` section define six buttons: four to move the layer left, right, up, or down and two to control whether it is visible or hidden.
+   - The `<div>` section defines the layer itself. The id attribute is set to the value "square". This id is used in the style sheet to refer to the layer and will also be used in your script.

If you load it into a browser, you should see the buttons and the "square" layer, but the buttons won't do anything yet. The script in Listing 15.5 adds