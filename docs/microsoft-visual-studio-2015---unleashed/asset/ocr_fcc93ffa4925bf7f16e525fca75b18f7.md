```
//Save data back to the server.
self.saveChanges = function () {
self.saveResult('');
$.ajax({
type: "POST",
url: "/api/bikelog/",
data: { logEntriesJson: ko.toJSON(self.logItems) },
success: function (response) {
self.mapRides(response);
self.saveResult('Saved');
$('#success').show();
$('#success').fadeOut(3000);
}
});
};
```