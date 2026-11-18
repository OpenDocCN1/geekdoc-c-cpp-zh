In Listing 9.2, you created a simple image viewer that allows the user to select a thumbnail image. When selected, the image is loaded into the viewing area, and a new page entry is pushed into the history. However, having the page in the history is not beneficial unless you can show the correct image when the user navigates with the back button in the browser or the script calls history.back or history.go. In this recipe, you will add the pop state event handler to catch the navigation event and load the right image and detail.

Add the highlighted section of code in Listing 9.3 to Listing 9.2 between the existing script lines as shown.

# Listing 9.3 Image Viewer with Pops: Catching the Pop State Event

```
...
<script>

// Set up the popstate page handler
window.addEventListener('popstate',popPage,false);

// variable to keep track of the current image
var currentImg = 1;

// history pop state event handler function
function popPage(event) {
  // get the state from the history
  currentImg = event.state;

  // set the image and title
  var imgTitle = 'Image ' + currentImg;
  document.getElementById('imgSlide').src = 'images/slide' + currentImg +
  ▶.jpg';
  document.getElementById('imageInfo').innerHTML = imgTitle;
  document.title = imgTitle;

  // show we popped a history event and the popped state
  var stateInfo = document.getElementById('stateInfo');
  stateInfo.innerHTML = 'History popped : ' + imgTitle + ' : state: ' +
  ▼JSON.stringify(event.state) + '<br>' + stateInfo.innerHTML;
}

// navigate to the next slide
function showImage(imgNum) {
  ...
```