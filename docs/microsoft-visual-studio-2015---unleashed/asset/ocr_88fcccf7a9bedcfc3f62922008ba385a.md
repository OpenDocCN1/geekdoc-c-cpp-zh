```
```javascript
$scope.saveChanges = function () {
    //Post the save data.
    LogSrv.post({ logEntriesJson: JSON.stringify($scope.logEntries) });

    //Update the log entries array.
    $scope.logEntries = LogSrv.query();

    //Update the UI to show value saved.
    $scope.saveResult = 'Saved';
    $('#success').show();
    $('#success').fadeOut(2000);
});
```
```