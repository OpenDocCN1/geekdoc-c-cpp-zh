# TABLE 4-1 Examples of Good and Bad Python Numbers

| Number | Good or Bad? | Reason |
|---|---|---|
| 1 | Good | A whole number (integer) |
| 1.1 | Good | A number with a decimal point |
| 1234567.89 | Good | A large number with a decimal point and no commas |
| -2 | Good | A negative number, as indicated by the starting hyphen |
| .99 | Good | A number that starts with a decimal point because it's less than 1 |
| $1.99 | Bad | Contains a $ |
| 12,345.67 | Bad | Contains a comma |
| 1101 3232 | Bad | Contains a space |
| 91740-3384 | Bad | Contains a hyphen |
| 123-45-6789 | Bad | Contains two hyphens |
| 123 Oak Tree Lane | Bad | Contains spaces and words |
| (267)555-1234 | Bad | Contains parentheses and hyphens |
| 127.0.0.1 | Bad | Only one decimal point is allowed |

> If you're worried that the number rules won't let you work with dollar amounts, zip codes, addresses, or anything else, stop worrying. You can store and work with all kinds of information, as you'll see shortly.

> The vast majority of numbers you use will probably match one of the first four examples of good numbers. However, if you happen to be looking at code used for more advanced scientific or mathematical applications, you may occasionally see numbers that contain the letter e or the letter j. That's because Python supports three different types of numbers, as discussed in the sections that follow.

# Integers

An integer is any whole number, positive or negative. There is no limit to its size. Numbers such as 0, -1, and 99999999999999 are all perfectly valid integers. From your perspective, an integer is just any valid number that doesn't contain a decimal point.

# Floats

A floating-point number, often called a float, is any valid number that contains a decimal point. Again, there is no size limit: 1.1 and -1.1 and 123456.789012345 are all perfectly valid floats.