```
01 .controller('CalculateCtrl', function ($scope, $ionicPopup, Log) {
02
03 //Define overall scope.
04 $scope.entry = { distance: '', time: '' };
05 $scope.pace = '';
06 $scope.log = Log.all();
07
08 $scope.calculatePace = function () {
09 $scope.pace = '';
10 document.getElementById('paceDisplay').style.display = 'none';
11
12 //Get data from .entry and calculate.
13 var pace = ($scope.entry.time / $scope.entry.distance);
14
15 //If a number, show results.
16 if (!isNaN(parseFloat(pace)) & isFinite(pace)) {
17 $scope.pace = pace.toFixed(2);
18 document.getElementById('paceDisplay').style.display = 'Block';
19 }
20 }
21
22 $scope.addEntry = function () {
23 //TODO: add the item to the log scope.
```