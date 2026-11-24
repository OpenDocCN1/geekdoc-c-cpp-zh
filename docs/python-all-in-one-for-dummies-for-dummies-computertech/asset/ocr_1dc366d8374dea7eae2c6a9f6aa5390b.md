you can do arithmetic (add, subtract, multiply, divide). For example, everybody knows that 1+1 = 2. The same doesn't apply to letters and words. The expression A+A doesn't necessarily equal B or AA or anything else because unlike numbers, letters and words aren't quantities. You can buy 12 apples at the store, because 12 is a quantity — a scalar value in programming jargon. You can't really buy a snorkel apples because a snorkel is a thing, it's not a quantity, number, or scalar value.

# Numbers

Numbers in Python must start with a number digit, (0–9); a dot (period), which is a decimal point; or a hyphen ( – ) used as a negative sign for negative numbers. A number can contain only one decimal point. It should contain no letters, spaces, dollar signs, or anything else that isn't part of a normal number. Table 4-1 shows example of good and bad Python numbers.

| Number | Okay? | Reason |
| :--- | :--- | :--- |
| 1 | Good | A whole number (integer) |
| 1.1 | Good | A number with a decimal point |
| 1234567.89 | Good | A large number with a decimal point and no commas |
| -.2 | Good | A negative number, as indicated by the starting hyphen |
| .99 | Good | A number that starts with a decimal point because it's less than one. |
| $1.99 | Bad | Contains a $ |
| 12,345.67 | Bad | Contains a comma |
| 1101 3232 | Bad | Contains a space |
| 91740-3384 | Bad | Contains a hyphen |
| 123-45-6789 | Bad | Contains two hyphens |
| 123 Oak Tree Lane | Bad | Contains spaces and words |
| (267)555-1234 | Bad | Contain parentheses and hyphens |
| 127.0.0.1 | Bad | Only one decimal point is allowed |

If you're worried that the number rules won't let you work with dollar amounts, zip codes, addresses or anything else, stop worrying. You can store and work with all kinds of information, as you'll see shortly.