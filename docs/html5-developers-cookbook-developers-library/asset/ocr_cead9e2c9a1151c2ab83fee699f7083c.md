```
```javascript
// Add the listener for deviceorientation events
window.addEventListener('deviceorientation', function(event) {
  // Check if the beta or gamma have changed
  if (parseInt(event.beta)!=tempBeta||parseInt(event.gamma)!=tempGamma) {
    // Set our beta and gamma variables
    tempBeta = parseInt(event.beta);
    tempGamma = parseInt(event.gamma);
  }

  // Set the adjustment variables
  var adjX = 0;
  var adjY = 0;
  var adjFactor = 3; // Scaling factor for bubble movement
  var adjMax = 40; // Maximum adjustment for bubble

  // Determine the new position of the bubble
  if (tempBeta*adjFactor > adjMax) {
    adjX = -adjMax;
  } else if (tempBeta*adjFactor < -adjMax) {
    adjX = adjMax;
  } else {
    adjX = tempBeta*adjFactor * -1;
  }
  if (tempGamma*adjFactor > adjMax) {
    adjY = -adjMax;
  } else if (tempGamma*adjFactor < -adjMax) {
    adjY = adjMax;
  } else {
    adjX = tempGamma*adjFactor * -1;
  }

  // Move the bubble to the new position
  cvsBubble.style.left = canvasX+adjX+'px';
  cvsBubble.style.top = canvasY+adjY+'px';

  // Set our span values for displaying the beta and gamma
  var spanBeta = document.getElementById('betaValue');
  var spanGamma = document.getElementById('gammaValue');
  spanBeta.innerHTML = tempBeta;
  spanGamma.innerHTML = tempGamma;

} , true);
}

// call the init function on page load
window.addEventListener('load',init,false);
```
```