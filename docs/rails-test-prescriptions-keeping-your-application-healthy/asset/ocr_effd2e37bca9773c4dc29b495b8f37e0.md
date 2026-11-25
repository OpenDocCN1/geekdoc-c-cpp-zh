+   - You also need to be careful about mocking methods that have side effects or that call other methods that might be interesting. The mock totally bypasses the original method, which means no side effect and no calling the internal method. Pro tip: saving to the database and outputting to the response stream are both side effects.
+   - Be very nervous if you are specifying a value as a result of a mock and then asserting the existence of the very same value. One of the biggest potential problems with any test suite is false positives, and testing results with mocked values is a really efficient way to generate false positives.
+   - A potentially larger problem is the type mismatch issue between the real method and values being used for mocks. Integration or acceptance testing can help with this problem, but that's not much help during development. I don't know that there's an automated way to ensure that mock values are actually valid possible results and still get the benefits of using mocks, so it's something to keep an eye on.

# 7.7 Comparing Mock Object Libraries

Now that we've spent some time exploring how mock objects work using Mocha, let's take a brief look at the various ways that the other popular Ruby mock libraries manage similar tasks. There are four packages that are currently popular:

+   - **FlexMock**
+     This is the original Ruby mock object package.
+   - **Mocha**
+     We've already discussed this at some length. It's quasi-official for Rails in that it is used in Rails core.
+   - **RSpec**
+     The RSpec library, described in more detail in Chapter 12, RSpec, on page 186, defines its own mock object package
+   - **RR**
+     Pronounced “Double Ruby,” it's the newest entry, with a more concise syntax than the other packages and unique advanced features.