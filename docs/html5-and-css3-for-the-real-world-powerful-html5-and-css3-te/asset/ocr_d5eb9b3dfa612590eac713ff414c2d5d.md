```
<script src="https://maps.googleapis.com/maps/api/js?key=API_KEY">
</script>
</body>
</html>
```

# Where to Get the API Key

You may have noticed in the code the link to the Google Maps API has the parameter key=API_KEY.

While the Google Maps API will work without an API key, it's a good idea to obtain one. Directions for obtaining an API key can be found in the Google Maps documentation.⁷

# Loading a Map

Now that we've included the Google Maps JavaScript file, we need to, first, add an element to the page to hold the map, and, second, provide a way for the user to call our determineLocation method by clicking a button.

To take care of the first step, let's create a fourth box in the sidebar of The HTML5 Herald below the three advertisement boxes. We'll wrap it inside an article element, as we did for all the other ads. Inside it, we'll create a div called mapDiv, and a form with a button for users to click to display their location. Let's also add a heading to tell the user what we're trying to find out:

```
<article class="ad-ad4*">
<div id="mapDiv">
<h1>Where in the world are you?</h1>
<form id="geoform">
<input type="button" id="geobutton" value="Tell us!">
</form>
</div>
</article>
```

We'll also add a bit of styling to this new HTML: