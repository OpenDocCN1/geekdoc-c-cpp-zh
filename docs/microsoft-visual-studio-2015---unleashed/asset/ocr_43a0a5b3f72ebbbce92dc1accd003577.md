```
contentType: 'application/json; charset=utf-8',
processData: true,
complete: function (response) {
if (response.status == 200) {
window.location = '/customer';
} else {
$('#result').html('Error saving customer.');
}
});
return false;
});
</script>
```