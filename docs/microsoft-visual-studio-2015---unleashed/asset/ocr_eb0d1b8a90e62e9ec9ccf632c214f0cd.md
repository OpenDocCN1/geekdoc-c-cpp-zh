```
function calculateSpeed(e) {

var dist = document.getElementById('distance').value;
var time = document.getElementById('time').value;

if (!isNaN(dist) && !isNaN(time)) {
    var avg = document.getElementById('averageSpeed');
    avg.textContent = (dist / (time / 60));
}
}
```