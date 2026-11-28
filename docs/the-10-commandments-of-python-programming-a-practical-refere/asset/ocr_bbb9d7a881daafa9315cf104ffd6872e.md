# Python Built-in Functions Reference Sheets

Built-in functions are those that are included with the Python installation. They are short snippets of code that perform a specific action or task and can be executed directly without the need for an external function or procedure to be created first. Many Python built-in functions are specifically designed for common tasks such as string manipulation, list handling, and mathematical operations. In this cheat sheet, we will look at some of the more important built-in Python functions.

| Operators (syntax) | Basic Meaning | Example Expression in Python |
| :--- | :--- | :--- |
| abs() | Return the absolute value of a number. | >>> abs(-1)
# OUTPUT:
>> 1 |
| aiter() | Return an asynchronous iterator for an asynchronous iterable. | >>> async def aiter(iterable):
...     async for element in aiter(iterable):
...         if element:
...             return True
...     return False |
| all() | Return True if all elements of the iterable are true. | >>> all([True, True, True])
OUTPUT:
True
>>> all([True, False, False])
OUTPUT:
False |
| any() | Return True if any element of the iterable is true. | >>> any([False, False, False])
OUTPUT:
False
>>> any([0, True, False])
OUTPUT:
True
>>> True |
| ascii() | Return a string with a printable representation of an object. | >>> ascii('A')
OUTPUT:
>> 'A' |
| bin() | Convert an integer number to a binary string. | >>> bin(100)
OUTPUT:
>> '0b1100100' |
| bool() | Return a Boolean value. | >>> bool(0)
OUTPUT:
False
>>> bool(1)
OUTPUT:
True |