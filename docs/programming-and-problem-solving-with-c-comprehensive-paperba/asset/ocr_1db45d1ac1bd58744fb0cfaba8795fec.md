# Stubs and Drivers

Suppose you were given the code for a module and your job was to test it. How would you test a single module by itself? First, it must be called by something (unless it is main). Second, it may have calls to other modules that aren't available to you. To test the module, you must fill in these missing links.

When a module contains calls to other modules, we can write dummy functions called stubs to satisfy those calls.

Stub A dummy function that assists in testing part of program. A stub has the same name and interface as a function that actually would be called by the part of the program being tested, but is usually much simpler in function. Driver A simple main function that is used to call a function being tested. The use of a driver permits direct control of the testing process.

A stub usually consists of an output statement that prints a message such as “Function such-and-such just got called.” Even though the stub is a dummy, it allows us to determine whether the function is called at the right time by main or another function.

A stub also can be used to print the set of values that are passed to it; this output tells us whether the module being tested is supplying the correct information. Sometimes a stub assigns new values to its reference parameters to simulate data being read or results being computed to give the calling module something on which to keep working. Because we can choose the values that are returned by the stub, we have better control over the conditions of the test run.

Here is a stub that simulates the Name function in the Profile program by returning an arbitrarily chosen string:

```
string Name()
// Stub for Name function in the Profile program
{
   cout << "Name was called here. Returning \"John J. Smith\"."
        << endl;
   return "John J. Smith";
}
```

This stub is simpler than the function it simulates, which is typical because the object of using a stub is to provide a simple, predictable environment for testing a module.

In addition to supplying a stub for each call within the module, you must provide a dummy program—a driver—to call the module itself. A driver program contains the bare minimum of code required to call the module being tested.

By surrounding a module with a driver and stubs, you gain complete control of the conditions under which it executes. This allows us to test different situations and combinations that may reveal errors. You write a test plan for a module, and then a driver implements that test plan.

Here is a test plan and a driver for the EvaluateCholesterol function in the Profile program. This test plan is based on the interpretation guidelines used to write the function. Each category is taken once. Case Study Follow-Up Exercise 1 asks you to determine if this test plan is sufficient.