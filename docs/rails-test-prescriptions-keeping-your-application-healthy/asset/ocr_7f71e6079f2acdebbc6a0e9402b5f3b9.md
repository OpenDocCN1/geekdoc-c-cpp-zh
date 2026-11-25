```
```javascript
authWithCallback: function(password, callbackFunction) {
  if authenticate {
    return callbackFunction(password);
  }
};
```
```

```
```javascript
describe("user stuff", function() {
  it('should call authenticate', function() {
    var myUser = Object.create(User);
    spyOn(myUser, 'authenticate');

    // do something
  });

  it('should authenticate with callback', function() {
    var myUser = Object.create(User);
    spy = jasmine.createSpy();
    myUser.authWithCallback('password', spy);

    //do something
  });
});
```
```

In the previous fragment, I create an object named myUser that knows about an authenticate() method and then use the spyOn method to create a spy for that method. At this point, the only thing the spy does is block the actual call to the authenticate() method and just return null. In the second spec, a bare spy is created and passed to the authWithCallback() method as the callback function.

So far, that’s not very helpful, but there are a few different ways to add useful behavior.

We can create an expectation on the spy, effectively testing to see if the mocked method has been called. Note that when using spyOn(), the spy is actually part of the object’s namespace, but the bare spy created using createSpy() can be used directly. So, you’d add the basic expectation like so:

```
```javascript
expect(myUser.authenticate).toHaveBeenCalled()
expect(myUser.authenticate).toHaveBeenCalledWith('password')

expect(spy).toHaveBeenCalled()
expect(spy).toHaveBeenCalledWith('password')
```
```