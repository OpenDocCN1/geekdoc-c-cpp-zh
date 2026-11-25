# **Words to Live By**

Any change to the logic of the program should be driven by a failed test.

A test should be as close as possible to the associated code.

If it’s not tested, it’s broken.

Testing is supposed to help for the long term. The long term starts tomorrow, or maybe after lunch.

It’s not done until it works.

Tests are code; refactor them too.

Start a bug fix by writing a test.

Part II of the book is about application data. Most of your Rails tests will cover model code, discussed in Chapter 5, *Testing Models with Rails Unit Tests*, on page 72. You’ll often need sample data to run tests, and Chapter 6, *Creating Model Test Data with Fixtures and Factories*, on page 81 talks about the two most common ways to manage test data. Sometimes, though, you just need to bypass normal behavior entirely, and Chapter 7, *Using Mock Objects*, on page 101 talks about the standard way of replacing normal program behavior as needed in testing.

The models are the back room of your code, and Part III talks about testing the user-facing parts of your application. In Chapter 8, *Testing Controllers with Functional Tests*, on page 128, we’ll talk about the standard Rails way of testing controllers, while Chapter 9, *Testing Views*, on page 139 discusses view testing. Increasingly, front-end code includes Ajax and JavaScript, discussed in Chapter 10, *Testing JavaScript and Ajax*, on page 155, which introduces the Jasmine framework for JavaScript testing.

The second half of the book is largely about extensions to core Rails testing. Part IV covers two of the biggest. Shoulda is covered in Chapter 11, *Write Cleaner Tests with Shoulda and Contexts*, on page 169, while RSpec gets its due in Chapter 12, *RSpec*, on page 186.

Part V of the book covers integration and acceptance testing that exercises your entire application stack. First, Rails core integration testing is covered in Chapter 13, *Testing Workflow with Integration Tests*, on page 215. Webrat and Capybara are tools that give integration tests