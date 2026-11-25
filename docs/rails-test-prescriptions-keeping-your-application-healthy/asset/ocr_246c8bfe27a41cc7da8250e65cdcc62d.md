setting the initial state of the session data. During the actual test, you should let the session be implicitly set by the controller actions being tested.

# 13.3 Simulating Multipart Interaction

The general structure of an integration test is pretty simple: make a bunch of controller calls, and validate that everything has worked out as planned.

The key to successful integration testing is to realize that integration tests have a different purpose than the detailed tests that already exist (or will exist) in your controller and model tests. Integration tests are for verifying end-to-end behavior of the application as a whole, not for testing the inner workings of your code. Attempting to use integration tests to fill the role of unit tests is not only going to make it harder to write the integration tests, but it’s also going to mean more test breakage when you make legitimate changes to the application.

The purpose of the integration test during development is to validate that data getting passed between the different parts of a larger whole is correctly being saved and correctly being used—you’re trying to avoid test gaps. The point of using an integration test as an acceptance test is to perform a high-level verification of the application’s behavior. In neither case do you need great levels of detail as to the specific HTML being output or the details of the model back end—that’s a job for the actual functional or unit tests. You’re trying to test the overall behavior of the system, without worrying about implementation details.

So, what should an integration test look like? Let’s make up an example from the Huddle project, the daily scrum support tool from Chapter 3, Writing Your First Tests, on page 42. Let’s assume that there are a number of pages from which a user can click a checkbox and add a user to a list of people to follow. At some point, the user can go to a page that lists all the people currently being followed, allowing the user to see their current status or send a message or something.

Create the integration test with the following command:

```
$ script/generate integration_test add_friends
```