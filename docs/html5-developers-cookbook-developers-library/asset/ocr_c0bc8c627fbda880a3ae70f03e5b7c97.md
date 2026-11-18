an image to view, and add a new history entry to track what has been viewed and allow the user to return to those images. Listing 9.2 shows the full code of the page to create the image viewer using history entries. The images and other assets referenced in the code listings are available from the book’s website for your use. Place the images in an images folder so they can be referenced in the showImage function of the code properly.

# Listing 9.2 Image Viewer: Creating Several History Entries

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>Image 1</title>
<style>
div#view ( height: 300px; )
div#view img ( height: 300px; )
div#row img ( height: 100px; )
a { cursor: pointer; }
</style>
</head>
<body>
<script>
// variable to keep track of the current image
var currentImg = 1;

// navigate to the next slide
function showImage(imgNum) {
// check if the History API is available
if ( typeof history.pushState === "undefined" ) {
// verify the image selected is not the current one
if ( currentImg === imgNum ) {
// set the image title
var imgTitle = "Image " + imgNum;

// next slide in history entries with state object and defaults
history.pushState({imgNum, imgTitle}, "Image" + imgNum );
document.getElementById("imgslide").src = "images/slide" + imgNum + ".jpg";
document.getElementById("imageinfo").innerHTML = imgTitle;

// set the current page title
document.title = "Image " + imgNum;
var stateInfo = document.getElementById("stateInfo")
stateInfo.innerHTML = imgTitle + "<br>" + stateInfo.innerHTML;
```