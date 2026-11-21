```
```javascript
var ride = {
    bikeType: 'Road',
    weather: 'Clear',
    distanceMiles: 22,
    timeMinutes: 90,
    averageSpeed: function () {
        return this.distanceMiles / (this.timeMinutes / 60);
    }
}
```
```