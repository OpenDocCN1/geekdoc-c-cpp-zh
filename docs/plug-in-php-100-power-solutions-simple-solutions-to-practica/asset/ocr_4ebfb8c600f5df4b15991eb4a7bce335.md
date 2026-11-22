If id is not an array, the display property of id is inspected. If its value is not 'none', the object is visible, so the Hide() plug-in is called. Otherwise, the object is visible, so the Show() plug-in is called.

# How To Use It

To use this plug-in, pass it an object to be hidden or shown. As in most cases, you can also pass an object ID or an array of objects and/or object IDs. The following example illustrates creating a couple of different elements and toggling between them:

```
<div id='democrat'><h2>Democrat Info/h2>
The Democratic Party is one of the world's oldest parties, and<br />
has the most registered voters of any party in the world as of<br />
2004. It is considered to be left of center.<p>
<a id='democrat' href='#'>Click to see Republican info</a></div>
<div id='republican'><h2>Republican Info/h2>
The Republican Party is often called the Grand Old Party or the<br />
GOP, despite being the younger of the two major parties. It is<br />
considered to be right of center.<p>
<a id='republican' href='#'>Click to see Democrat info</a></div>
<script>
window.onload = function()
{
Hide('republican')
O('democrat').onclick = toggle
O('republican').onclick = toggle
function toggle()
{
HideToggle(Array('democrat', 'republican'))
}
}
</script>
```

In the HTML section, two divs are created, one for information on the U.S. Democratic Party, and the other for the U.S. Republican Party. After the informational text (taken from Wikipedia) each div also includes a link with which the alternate information can be displayed.

In the `<script>` section, the second div (with the ID of 'republican') is hidden so that only one div is shown. The other div could be hidden instead, but one of them must be hidden to start with in order for the toggling to work.

Then two attachments are made, one to each onclick event of the divs. They simply attach the function toggle() to the events, remembering that by leaving out the brackets the function is attached to the event, rather than the value returned by the function being attached.

Finally, the toggle() function calls the HideToggle() plug-in, passing it both of the div IDs. Since one is shown and one is hidden, toggling them both replaces one with the other.