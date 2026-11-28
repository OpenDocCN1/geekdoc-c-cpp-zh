tokenoffset() is always located on the first character following the last character parsed.

The syntax of tokenoffset() is

tokenoffset()

and

tokenoffset( i, newoffset)

The first returns the current offset value. The second resets the parser's location within the string.

# tokenwchars(), tokenpchars(), and tokenqchars()

tokenwchars(), tokenpchars(), and tokenqchars() allow resetting the current wchars, pchars, and qchars. As with tokenoffset(), they come in two syntaxes.

With one argument, i, they return the current value of the setting. With two arguments, i and newvalue, they reset the value.

Resetting in the midst of parsing is an advanced issue. The most useful of these functions is tokenqchars(), since for interactive grammars, it is sometimes necessary to switch on and off a certain parsing character such as /, which in one context means division and in another is a file separator.

# tokenallownum and tokenallowhex()

These two functions allow obtaining the current values of allownum and allowhex and resetting them.

# Conformability

tokeninit(wchars, pchars, qchars, allownum, allowhex):
wchars: 1 x 1 (optional)
pchars: 1 x Cp (optional)
qchars: 1 x Cq (optional)
allownum: 1 x 1 (optional)
allowhex: 1 x 1 (optional)
result: transformorphic

tokeninitstata():
result: transformorphic

tokenset(i, s):
t: transformorphic
s: 1 x 1
result: void

tokengetall(i):
t: transformorphic
result: 1 x k

tokenget(i), tokenpeek(i), tokenrest(i):
t: transformorphic
result: 1 x 1