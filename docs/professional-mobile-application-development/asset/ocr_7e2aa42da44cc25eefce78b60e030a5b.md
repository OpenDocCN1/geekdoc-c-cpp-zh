Here is a basic example of checking your accelerometer data on the x-axis:

```
var shakeCount = 5;
var xShakes = [];
Titanium.Accelerometer.addEventListener('update', function(e)
{
    if (shakeCount > 0)
    {
        Ti.API.debug("accelerometer - x:"+e.x+" y:"+e.y+" z:"+e.z);
        xShakes.push(e.x);
        shakeCount--;
    }
    else
    {
        Ti.Accelerometer.removeEventListener('update');
        WhipItGood(xShakes[0], xShakes[3]);
    }
});
```

```
var shakeThreshold = 1.5;
function WhipItGood(int x1, int x2)
{
    if ((x1 - x2) >= Math.abs(shakeThreshold))
    {
        Ti.API.info("It can be said that on the x axis this device has been Whipped well.*");
        GetRandomDerbyPlayer();
    }
}
```

```
function GetRandomDerbyPlayer()
{
    //Get a random Number (at last count our record count was around 25k
    var randomNumber=Math.floor(Math.random()*25001)
    derbyService.getDerbyPlayerById(randomNumber, randomDerbyCallback);
}
```

```
function randomDerbyCallback(data)
{
    if (data.length > 0)
    {
        //You received a random derby player.
    }
}
```

```
//This would live in derbyservice.js
this.getDerbyPlayerById = function (queryVal, successFunction)
{
    //OData Filter to look for Teams BY City BY Name
    var serviceString = baseServiceUrl +
    "DerbyNames?$filter=DerbyNameId eq '"+ queryVal + "'";
    odata.getData(serviceString, successFunction);
}
```