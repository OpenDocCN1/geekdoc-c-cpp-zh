# Selected cctype Functions (continued)

| Function | Details |
| :--- | :--- |
| `isspace(ch)` | **Header File:** cctype

**Description:**
Accepts a char argument. Returns true if the argument is a whitespace character. Whitespace characters are any of the following:
* space......... ' '
* newline......... '\n'
* tab............. '\t'
* vertical tab...... '\v'
Otherwise, it returns false.

**Example:**
if (isspace(ch))
    cout << ch << " is whitespace.\n"; |
| `isupper(ch)` | **Header File:** cctype

**Description:**
Accepts a char argument. Returns true if the argument is an uppercase letter. Otherwise, it returns false.

**Example:**
if (isupper(ch))
    cout << ch << " is uppercase.\n"; |
| `tolower(ch)` | **Header File:** cctype

**Description:**
Accepts a char argument. Returns the lowercase equivalent of its argument.

**Example:**
ch = tolower(ch); |
| `toupper(ch)` | **Header File:** cctype

**Description:**
Accepts a char argument. Returns the uppercase equivalent of its argument.

**Example:**
ch = toupper(ch); |