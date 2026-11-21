```
this.block : block
    ! scope of i_stage limited to block
    integer :: i_stage
    ...   ! code with multiple exit points
    exit this.block
    ...   ! normal program flow
end block this.block
```

# 7.5 Character String Expressions

101. For portability, use the lexical comparison functions ll, il, lge, and lgt to compare character strings.

If there is any chance your program will be used on more than one platform, where the default character set may be different than the one the program is developed on, write:

```
if ( ll ( string1, string2 ) ) ...
```

and not the relational operator < as in

```
if ( string1 < string2 ) ...
```

The reason for this is that the “collating sequence,” the ordering of the letters, digits, and special characters, differs between character sets, but “alphabetical order” is required by the standard, so A < B ... < Z. The relational operators use the ordering of the native character set. When that ordering changes, such as when a program that was developed on a machine using the ASCII character set is run on a machine that uses the EBCDIC character set, the results of the program may differ from the intended results.

The same issue occurs with the char and ichar intrinsic functions. These convert characters to the numeric ordinal of the machine’s default character set and back. Since the ordinals can vary between character sets, it is usually best to specify them directly in terms of the ASCII character set. The achar and ichar intrinsic functions are used to internally convert between ASCII numerical values and whatever character set is in use.

The following is a simple function to convert a string to lowercase. It is written in terms of the ASCII character set. For portability, it uses achar and ichar to ensure it will work on other character sets.

# Listing 7.4: Function To.lower

```
elemental function To_lower ( string ) result &
    (return_string)
    character (len=*), intent (in) :: string
    character (len=len (string)) :: return_string
```