# Mock objects

A mock object is a simplified replacement for part of a program whose behavior is easier to control and predict than the thing it is replacing. For example, we may want to test that our program does the right thing if an error occurs while reading a file. To do this, we write a function that wraps fs.readFileSync:

```
const mockReadFileSync = (filename, encoding = 'utf-8') => {
  return fs.readFileSync(filename, encoding)
}
```

and then modify it so that it throws an exception under our control. For example, if we define MOCK_READ_FILE_CONTROL like this:

```
const MOCK_READ_FILE_CONTROL = [false, false, true, false, true]
```

then the third and fifth calls to mockReadFileSync throw an exception instead of reading data, as do any calls after the fifth. Write this function.

# Setup and teardown

Testing frameworks often allow programmers to specify a setup function that is to be run before each test and a corresponding teardown function that is to be run after each test. (setup usually re-creates complicated test fixtures, while teardown functions are sometimes needed to clean up after tests, e.g., to close database connections or delete temporary files.) Modify the testing framework in this chapter so that if a file of tests contains something like this:

```
const createFixtures = () => {
  ... do something...
}
```

```
hope.setup(createFixtures)
```

then the function createFixtures will be called exactly once before each test in that file. Add a similar way to create a teardown function with hope.teardown.

# Multiple tests

Add a method hope.multiTest that allows users to specify multiple test cases for a function at once. For example, this:

```
hope.multiTest('check all of these', functionToTest, [
  ['arg1a', 'arg1b', 'result1'],
  ['arg2a', 'arg2b', 'result2'],
  ['arg3a', 'arg3b', 'result3']
])
```

should be equivalent to this:

```
hope.test('check all of these 0',
  () => assert(functionToTest('arg1a', 'arg1b') == 'result1')
)
hope.test('check all of these 1',
  () => assert(functionToTest('arg2a', 'arg2b') == 'result2')
)
hope.test('check all of these 2',
  () => assert(functionToTest('arg3a', 'arg3b') == 'result3')
)
```