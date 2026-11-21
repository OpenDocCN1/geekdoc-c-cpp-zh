```
01 .controller('LogCtrl', function ($scope, $ionicPopup, Log) {
02   $scope.logItems = Log.all();
03
04   $scope.clear = function () {
05     var confirmPopup = $ionicPopup.confirm({
06       title: 'My Run / My Ride',
07       template: 'Are you sure you want to clear your entire log?'
08     });
09     confirmPopup.then(function (res) {
10       if (res) {
11         //Clear the log.
12         $scope.logItems = Log.clear();
13       } else {
14         //Do nothing.
15       }
16     });
17   }
18 })
```