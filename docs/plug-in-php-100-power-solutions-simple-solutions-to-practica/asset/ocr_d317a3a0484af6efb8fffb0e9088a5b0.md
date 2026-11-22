Next, each argument is processed through the CleanupString() plug-in to ensure that they are in the formats required:

```
number = CleanupString(number, true, false, true, true)
month = CleanupString(month, true, false, true, true)
year = CleanupString(year, true, false, true, true)
```

After that, the variable left is assigned the first 4 digits of number, cclen is set to the card number's length, and chksum is initialized to 0:

```
var left   = number.substr(0, 4)
var cclen  = number.length
var chksum = 0
```

Next, several if() ... else if() statements check that left contains a valid sequence that matches a known brand of credit card and, if it does, that the card number length in ccLen is correct for the card type. If left doesn't match a known card, or it matches one but ccLen is the wrong length, then the plug-in returns false to indicate that the card didn't verify.

If these initial tests are passed, the card's checksum is then calculated using an algorithm invented by IBM scientist Hans Peter Luhn (for further details see en.wikipedia.org/wiki/Luhn_algorithm), like this:

```
for (var j = 1 - (cclen & 2) ; j < cclen ; j += 2)
    if (j < cclen) chksum += number[j] * 1

for (j = cclen & 2 ; j < cclen ; j += 2)
{
    if (j < cclen)
    {
        d = number[j] * 2
        chksum += d < 10 ? d : d - 9
    }
}
```

```
if (chksum % 10 != 0) return false
```

Finally, the date is looked up and compared to the values supplied to the plug-in, so that even if the card has validated this far, the plug-in will still return false if the card has expired:

```
var date = new Date()
date.setTime(date.getTime())
if (year.length == 4) year = year.substr(2, 2)

if (year > 50)            return false
else if (year < (date.getFullYear() - 2000)) return false
else if ((date.getMonth() + 1) > month       return false
else                      return true
```