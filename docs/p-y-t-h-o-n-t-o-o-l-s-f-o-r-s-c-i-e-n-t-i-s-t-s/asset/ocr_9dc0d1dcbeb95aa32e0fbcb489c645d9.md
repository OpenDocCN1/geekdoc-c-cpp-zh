your code and output, you might need to go back later and either delete all the lines containing print() or comment them out (by placing a # at the start of the line) so that they don't run.

For large programs, a better choice is to use the logging module. This module is part of the standard library that ships with Python, and it can provide a customized report on what your program is doing at any location you choose. Five logging levels let you categorize messages by importance. These are listed in Table 10-3.

# Table 10-3: Python's Logging Levels

| Level | Function | Description |
| :--- | :--- | :--- |
| DEBUG | logging.debug() | Detailed information for diagnosing problems |
| INFO | logging.info() | Confirmation that things are working as expected |
| WARNING | logging.warning() | Unexpected event or potential future problem in working code |
| ERROR | logging.error() | An error prevented the code from functioning as intended |
| CRITICAL | logging.critical() | A serious error that may halt the program |

Large programs that require logged messages are difficult to write in a console, so enter the following example in Spyder's text editor and save it with a name like logging.py. This code uses logging to check that a vowel-counting program is working correctly:

```
import logging
logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
word = 'scarecrow'
VOWELS = 'aeiouy'
num_vowels = 0
for letter in word:
    if letter in VOWELS:
        num_vowels += 1
        logging.debug("Letter & vowel count = %s-%s", letter, num_vowels)
```

Save the file and press F5 (or click the Run button) to execute the code. You should see this general output:

```
In [86]: runfile('C:/Users/hanna/spyder-py3/temp.py', wdir='C:/Users/hanna/spyder-py3')
202x-09-27 14:37:30,578 DEBUG - letter & vowel count = s-0
202x-09-27 14:37:30,580 DEBUG - letter & vowel count = c-0
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = a-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = r-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = e-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = r-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = c-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = o-3
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = w-3
```