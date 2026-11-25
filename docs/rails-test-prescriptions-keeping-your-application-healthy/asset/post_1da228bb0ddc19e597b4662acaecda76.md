
more suitable for regular development, you can try the jazz_money gem,3 which uses the harmony gem to execute JavaScript from a Ruby process, meaning that your Jasmine tests really do run in a terminal session.

3. As I write this, the jazz_money gem is, wait for it...between versions strongly enough that I don't think it's going to be helpful to provide detailed installation instructions. See http://github.com/pivotalexperimental/jazz_money for current updates.

## 10.5 Writing Jasmine Tests

It doesn't help to know how to run a Jasmine test unless you know how to write one. Jasmine's syntax is as much like RSpec as you can imagine, given that it's JavaScript and not Ruby. If you aren't already familiar with RSpec's basics, it might be worth going to Chapter 12, RSpec, on page 186 and then coming back here.

As with RSpec, the basic units of a Jasmine test are denoted with describe() and it(). Where Ruby uses blocks, JavaScript uses anonymous functions, giving you something like this:

```javascript
describe("on my edit page", function() {

  beforeEach(function() {
    clearMyValues();
  });

  it("should do something neat on start", function() {
    initValues();
    expect(userCount).toEqual(2);
  });

});
```

As with RSpec, describe() creates a group of several related tests, the beforeEach() function defines a callback that is executed before each test, and it() describes a test. The method pair expect() and toEqual() are the Jasmine equivalent of a matcher. To negate the matcher, you chain in a not() method, as in expect(userCount).not.toEqual(2).

You can nest describe() methods, and the semantics of defining multiple beforeEach() functions are exactly as with the Ruby libraries we've discussed—outermost first. There is an analogous afterEach() method that is performed after each test, and that, as you'd expect, is executed in innermost first order. Both the beforeEach() and afterEach() methods can also be placed outside any describe() method, in which case the function applies to all tests in the file. One twist unique to Jasmine is that any individual spec can define its own after functionality by defining a this.after method anywhere within its body that takes a function argument:

```javascript
it('does something', function() {
    this.after(function() { cleanUp(); });
});
```

Cleanup at the individual spec level is sometimes necessary to clear global information about the DOM or event handlers that would otherwise be persisted between tests.

Jasmine defines about a dozen default matchers. See the Jasmine docs at http://pivotal.github.com/jasmine/matchers.html for a full list. Here are the most useful. These should be reasonably self-explanatory.

```javascript
expect(obj).toBeFalsy;
expect(obj).toBeGreaterThan(value)
expect(num).toBeLessThan(value);
expect(obj).toBeNull();
expect(obj).toBeTruthy;
expect(array).toContain(value);
expect(obj).toEqual(value);
expect(str).toMatch(regex);
```

Jasmine makes it easy to add your own custom matchers. The first step is to define the matcher. You have two different parameters to worry about. The actual value, meaning the argument to the expect() method, is exposed as this.actual. Any arguments you want to pass to the matcher itself as part of the matcher logic you can just pass as a straightforward argument list. The matcher function needs to return true if the matcher passes. So, a sample matcher might look like this:

```javascript
function(expected_name) {
    return this.actual.name === expected_name;
}
```

To actually use the matcher, it needs to be registered with Jasmine using the addMatcher() function, which is available inside any before() or it() method. The matcher can be defined inline inside addMatcher(), as follows:

```javascript
beforeEach(function() {
    this.addMatchers({
        toHaveTheName: function(expected_name) {
            return this.actual.name === expected_name;
        }
    });
});
```

You don't actually have to define the matcher function inline, of course. The function can be defined anywhere, assigned to a variable, and referenced within the addMatchers() function. For that matter, beforeEach() here can also be defined globally in a helper file.

Of course, saying that we can define the method globally begs the question of exactly how the Jasmine gem determines what files to load, both for testing and as the application to be tested. Unlike Test::Unit and RSpec, which infer these items from the file system, the Jasmine gem determines the boundaries of the test suite from entries in the spec/javascripts/support/jasmine.yml file.

The first thing you can do in the jasmine.yml file is specify the JavaScript source libraries to load from:

```
Download hudson/jobs/spec2/jsp/javascripts/support/jasmine.yml
src_files:
  - public/javascripts/prototype.js
  - public/javascripts/effects.js
  - public/javascripts/controls.js
  - public/javascripts/dragdrop.js
  - public/javascripts/application.js
  - public/javascripts/**/*.js
```

Each line here is a different pattern, and any JavaScript files that match the pattern are loaded and available to be accessed from Jasmine files. The files are loaded in order, which explains why you'd specify individual files even though the wildcards in the last line cover all of them. By specifying what files go first, you can make sure that any dependencies between the files are managed.

Although the JavaScript file list is probably what you would need to edit the most, the jasmine.yml file also allows you to specify CSS files that can be used for DOM testing, helper files with, say, custom matcher functions, and the location of the actual Jasmine spec files.

Jasmine has a very flexible and feature-rich mock framework, which Jasmine refers to as spies. You declare a spy with the spyOn() method, which takes two arguments. The first argument is an object, and the second argument is a string that is the name of a method to which the object responds. You can also declare an empty spy with Jasmine's createSpy() method. So:

```javascript
var User = {
  username: 'zachary',
  authenticate: function(password) {
    return someWebServiceCall(this.username, password);
  },
};
```

```javascript
authWithCallback: function(password, callbackFunction) {
  if authenticate {
    return callbackFunction(password);
  }
};
```

In the previous fragment, I create an object named myUser that knows about an authenticate() method and then use the spyOn method to create a spy for that method. At this point, the only thing the spy does is block the actual call to the authenticate() method and just return null. In the second spec, a bare spy is created and passed to the authWithCallback() method as the callback function.

So far, that’s not very helpful, but there are a few different ways to add useful behavior.

We can create an expectation on the spy, effectively testing to see if the mocked method has been called. Note that when using spyOn(), the spy is actually part of the object’s namespace, but the bare spy created using createSpy() can be used directly. So, you’d add the basic expectation like so:

```javascript
expect(myUser.authenticate).toHaveBeenCalled()
expect(myUser.authenticate).toHaveBeenCalledWith('password')

expect(spy).toHaveBeenCalled()
expect(spy).toHaveBeenCalledWith('password')
```

We can augment the spy when it is created to change the default behavior of just returning null. These methods work with spies created with either spyOn() or createSpy().

```javascript
spyOn(myUser, 'authenticate').andCallFake(aFunction);
spyOn(myUser, 'authenticate').andCallThrough();
spyOn(myUser, 'authenticate').andReturn(arg);
spyOn(myUser, 'authenticate').andThrow(exception)
```

The andCallFake() method takes a method as an argument and invokes that method when the spy is called, exactly analogous to a Ruby mock package taking a block as an argument. The andCallThrough() method is unusual in that it allows for spy-like watching behavior and also calls the original method as though there was no spy. Both andReturn() and andThrow() specify the behavior of the fake method when called, again similar to the Ruby mock packages we've already seen.

## 10.6 Integrating Jasmine with Dynamic Rails

If you are reading about Jasmine in this particular book, then you probably are most interested in testing JavaScript that interacts with your Rails application. Meaning that much of what you want to test will be dependent on the particular DOM structure of your pages and the event bindings that you create. Jasmine is designed to be DOM and framework agnostic, so it doesn't offer out-of-the-box support for tight Rails integration. However, with a little elbow grease, it is possible to write Jasmine specs that use the output of your Rails app as DOM fixtures. There are a couple of ways to do this; the mechanism outlined here comes from JB Steadman on Pivotal's blog at http://pivotallabs.com/users/jb/blog/articles/1152-javascripttests-bind-reality-.

The idea here is to write a script that does nothing but generate HTML and put it in a temporary file for later loading by Jasmine. The original Pivotal version used RSpec for this purpose, on the theory that the files would then be generated as part of your regular test suite. But there's nothing magical about RSpec here except that RSpec already has the Rails environment loaded and primed for easy querying. What you need is to add a line like the following to any RSpec spec, integration test, or whatever, which is generating HTML that you'd like to use in a later Jasmine test.

```
save_fixture(response.body, 'body', 'project_file')
```
