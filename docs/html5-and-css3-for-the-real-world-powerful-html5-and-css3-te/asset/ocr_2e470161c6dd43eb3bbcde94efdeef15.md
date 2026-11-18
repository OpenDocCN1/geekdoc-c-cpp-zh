![](bbox=[0.3, 0.08, 0.72, 0.13])

Figure 4.5. The search input type is styled to resemble the operating system's search fields

On Apple devices, the search field has rounded corners by default in Chrome, Safari, and Opera, matching the devices' search field appearance. On touch pads with dynamic keyboards, the "go" button appears as a search icon or the word "search," depending on the device. If you include the non-standard results attribute, Chrome and Opera will display a magnifying/looking glass icon within the form field.

While you can still use type="text" for search fields, the new search type is a visual cue as to where the user needs to go to search the site, and provides an interface to which the user is accustomed. The HTML5 Herald has no search field, but here's an example of how you'd use it:

```
<form id="search" method="get">
<label for="s">Search<label>
<input type="search" id="s" name="s">
<input type="submit" value="Search">
</form>
```

Since search, like all the new input types, appears as a regular text box in nonsupporting browsers, there's no reason not to use it when appropriate.

# Email Addresses

The email type (type="email") is, not surprisingly, used for specifying one or more email addresses. It supports the Boolean multiple attribute, allowing for multiple comma-separated (with optional space) email addresses.

Let's change our form to use type="email" for the registrant's email address:

```
<label for="email">My email address is</label>
<input type="email" id="email" name="email">
```

If you change the input type from text to email, as we've done here, you'll notice no visible change in the user interface; the input still looks like a plain text field. However, there are differences behind the scenes.