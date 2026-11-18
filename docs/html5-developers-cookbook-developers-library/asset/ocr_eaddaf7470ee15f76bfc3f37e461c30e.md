```
<td class="numDistance"><div id="myPosLat"></div></td>
</tr>
<tr>
<td>Longitude:</td>
<td class="numDistance"><div id="myPosLng"></div></td>
</tr>
<tr>
<td colspan="2"><div id="watchStatus"></div></td>
</tr>
</table>
</div>
</div>
</body>
</html>
```

Let's look at Listing 10.4 in a bit of detail. When the page loads, the initMap function is called and initializes the map on the page. We have chosen coordinates for New York City, but you could easily set a different starting center for the map or load the map only when the watch starts. In the initMap, you create a polyline layer on top of the map, which will allow you to connect the coordinates from the watch and display the “path” to the viewer. The map is now initialized, and you can begin the watch of position.

To start, the Start Watch button is clicked or tapped. As normal, you should be asked to confirm you want to share your location information. Once clicked, the startWatch function will be called. In the startWatch function, you check that there is no watch process already running by checking the global watch ID variable. This prevents more than one watch process from being started. You then set the position options and call the watchPosition method. The return of watchPosition, the watch ID, is then stored in the watchid variable so that you can use it to stop the process later with the clearWatch.

When the watchPosition returns with a location object, you pull out the latitude and longitude properties, create a latitude and longitude object, and then calculate the distance with the last latitude and longitude coordinates with the Google computeDistanceBetween method. In this case, you pass into the method the new coordinate, the last coordinate, and a constant value, informing the function that you want the return value in miles. You then check this distance to see whether it is greater than a quarter of a mile so that you do not flood the map with markers. If the next point is more than the distance, then you push onto the poly path array of points the new coordinate and add a new marker. Pushing the coordinate onto the array updates the line on the map, so with each new point the path will grow, showing where you have been, as shown in Figure 10.4.

This recipe shows how you can access the browser’s location and be notified whenever that position changes. This information can be used for a wide array of applications including integration with databases of location-based services such as the Yahoo Query Language and the beta of Google Places to show nearby places of interest.