# The for Loop

Form:
for (initialisation; test; update)
statement;

for (initialisation; test; update)
{
  statement;
  statement;
}

Example:
for (count = 0; count < 10; count++)
  cout << count << endl;

for (count = 0; count < 10; count++)
{
  cout << "The value of count is ";
  cout << count << endl;
}

# The switch/case Construct

Form:
switch (integer-expression)
{
  case integer-constant:
    statement(s);
    break;
  case integer-constant:
    statement(s);
    break;
  default:
    statement;
}

Example:
switch (choice)
{
  case 0 : cout << "You selected 0.\n";
           break;
  case 1 : cout << "You selected 1.\n";
           break;
  default: cout << "You did not select 0 or 1.\n";
           cout << '\n';
}

# Using cout

Requires <iostream> header file.

Commonly used stream manipulators
| Name | Description |
| --- | --- |
| endl | advances output to the beginning of the next line. |
| fixed | sets fixed point notation |
| left | sets left justification |
| right | sets right justification |
| setprecision | sets the number of significant digits |
| setw | set field width |
| showpoint | forces decimal point & trailing zeros to display |

Example:
cout << setprecision(2) << fixed
     << left << x << endl;

Member functions for output formatting
| Name | Description |
| --- | --- |
| .precision | sets the number of significant digits |
| .setf | sets one or more ios flags |
| .unsetf | clears one or more ios flags |
| .width | sets field width |

Example:
cout.precision(2);

# Using cin

Requires <iostream> header file

Commonly used stream manipulators
| Name | Description |
| --- | --- |
| setw | sets field width |

Member functions for specialized input
| Name | Description |
| --- | --- |
| .getline | reads a line of input as a C-string |
| .get | reads a character |
| .ignore | ignores the last character entered |
| .width | sets field width |

# Some Commonly Used Library Functions

| Name | Description |
| --- | --- |
| (The following require <cstdlib>) | |
| atof | Converts C-string to float |
| atoi | Converts C-string to int |
| atol | Converts C-string to long int |
| rand | Generates a pseudo-random number |
| srand | Sets seed value for random numbers |
| (The following require <cctype>) | |
| islower | Returns true if char argument is lowercase |
| isupper | Returns true if char argument is uppercase |
| tolower | Returns the lowercase equivalent of the char argument |
| toupper | Returns the uppercase equivalent of the char argument |
| (The following require <cmath>) | |
| pow | Raises a number to a power |
| sqrt | Returns square root of a number |
| abs | (The following require <cstring>) |
| strcpy | Copies one C-string to another C-string |
| strlen | Returns the length of a C-string |