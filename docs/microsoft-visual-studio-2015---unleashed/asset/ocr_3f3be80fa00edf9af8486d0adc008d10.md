```
app.factory('LogSrv', ['$resource',
function ($resource) {
return $resource('/api/bikelogsrv/', {}, {
query: { method: 'GET', params: {}, isArray: true }
});
}]);
```