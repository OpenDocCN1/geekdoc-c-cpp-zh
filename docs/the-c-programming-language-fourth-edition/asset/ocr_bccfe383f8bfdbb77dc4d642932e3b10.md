task 1:

task 2:

set_value()

get()

future

promise

set_exception()

value

The “value” in this diagram is technically known as the _shared state_ (§iso.30.6.4). In addition to

# Section 42.4.1

# future and promise

1237

the return value or exception, it contains the information needed for two **threads** to safely exchange the information. At a minimum, a shared state must be able to hold:

+   • A value of the appropriate type or an exception. For a **future** “returning void” the value is nothing.

+   • A ready bit to indicate whether a value or exception is ready to be extracted by a **future**.